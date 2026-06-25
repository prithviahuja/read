# GLEUHR Call Auditor — Server Workflow (Complete Reference)

This document explains, in detail, how the `server/` service works end-to-end:
what each file does, which tools/libraries are used, how files import each other,
how every function is called, and the exact path a request takes from an uploaded
call recording to a scored JSON response.

> **One-line summary:** A call recording comes in → the audio is cleaned →
> Whisper guesses the language → the language picks a transcription vendor
> (English → ElevenLabs, everything else → Soniox) → the call is transcribed with
> speaker labels and timestamps → OpenAI writes a summary and scores the
> counsellor against a role-specific rubric → a single JSON document is returned.

---

## 1. The Big Picture

```
                         ┌─────────────────────────────────────────────┐
   Audio / Webhook  ───► │  api.py   (FastAPI app, the public service)  │
                         │  port 8080 (start_server.ps1) / 8000 default │
                         └───────┬───────────────┬───────────────┬──────┘
                                 │ includes      │ includes      │ own route
                                 ▼               ▼               ▼
                    pyannote_pipeline.py   json_pipeline.py   /detect-language
                    /detect-language/      /detect-language/   (file upload)
                       pyannote               json
                    (diarized chunks)      (CRM webhook)
                                 │               │               │
                                 └───────┬───────┴───────────────┘
                                         ▼
                        ┌────────────────────────────────────┐
                        │  engine.py   (the standalone core)  │
                        │  preprocess · Whisper detect ·      │
                        │  transcribe · summarize · cleanup   │
                        └───────────────┬────────────────────┘
                                        │ uses
                                        ▼
                        ┌────────────────────────────────────┐
                        │  app.py   (rubrics + scoring + the  │
                        │  whole-file pipeline `run_full`)    │
                        └────────────────────────────────────┘
                                        │ calls (subprocess)
                                        ▼
                              df_enhance_shim.py  (DeepFilterNet denoise)
```

There are **three ways in** (three HTTP endpoints), but they all funnel into the
**same processing core**. The differences are only in *how the audio arrives* and
*how diarization (speaker separation) is done*.

---

## 2. Files in `server/`

| File | Role | Imported by | Has HTTP routes? |
|------|------|-------------|------------------|
| `api.py` | **Main FastAPI app.** Wires everything together. Owns `/detect-language`. | (entry point) | ✅ `/detect-language` |
| `engine.py` | **Standalone core.** Audio preprocessing, Whisper language ID, transcription backends, OpenAI summary. No dependency on other project files. | `api.py`, `app.py`, `time_pipeline.py`, `json_pipeline.py`, `pyannote_pipeline.py`, `auto.py` | ❌ library |
| `app.py` | **Rubrics + scoring + whole-file pipeline** (`run_full`). Also a self-contained FastAPI app exposing `/process` (optional). | `api.py`, `time_pipeline.py`, `json_pipeline.py`, `pyannote_pipeline.py` | ✅ `/process` (only if run directly) |
| `time_pipeline.py` | **Library.** `run_full_timed()` — whole-file transcription that keeps **real timestamps**. The default pipeline used by `/detect-language` and the JSON webhook. | `api.py`, `json_pipeline.py` | ❌ library |
| `pyannote_pipeline.py` | **Diarized variant.** Splits audio into per-speaker chunks with pyannote, transcribes them in parallel. Owns `/detect-language/pyannote`. | `api.py` (router) | ✅ `/detect-language/pyannote` |
| `json_pipeline.py` | **Webhook entry.** Receives a CRM JSON payload, downloads the recording, runs the timed pipeline. Owns `/detect-language/json`. | `api.py` (router) | ✅ `/detect-language/json` |
| `df_enhance_shim.py` | **DeepFilterNet denoiser**, run as a **subprocess** under Python 3.12. Not imported — invoked via the command line. | (subprocess only) | ❌ CLI tool |
| `auto.py` | **Standalone CLI** (a.k.a. "Step 1 / detect"). Batch language detection over a folder. Not part of the web service. | (entry point) | ❌ CLI tool |
| `start_server.ps1` | Launcher. Starts `api:app` on the **venv** interpreter, port 8080. | (entry point) | — |
| `.env` | API keys & tunables. | loaded by `engine.py` / `app.py` | — |
| `uploads/` | Scratch directory for incoming/downloaded audio. | — | — |

---

## 3. Tools & Libraries Used

| Tool / Library | Where | Why |
|----------------|-------|-----|
| **FastAPI** | `api.py`, `app.py`, routers | HTTP framework; defines the endpoints. |
| **Uvicorn** | `start_server.ps1`, `__main__` blocks | ASGI server that actually runs FastAPI. |
| **pydub** + **ffmpeg** | `engine.py`, `app.py`, `pyannote_pipeline.py` | Decode/convert audio: mono, 16 kHz, normalize, slice chunks. (ffmpeg must be on PATH.) |
| **faster-whisper** | `engine.py` | Local language identification (LID). Model `base`, CPU, int8 by default. |
| **DeepFilterNet** (`df`) | `df_enhance_shim.py` | Best-quality denoise. Needs torch + Python 3.12; run as a subprocess. |
| **ffmpeg `afftdn`** | `engine.py` | Light denoise fallback if DeepFilter is unavailable. |
| **ElevenLabs** (`scribe_v2`) | `engine.py`, `app.py`, `time_pipeline.py` | Speech-to-text for **English** calls (with diarization + word timestamps). |
| **Soniox** (`stt-async-v4`) | `engine.py`, `app.py`, `time_pipeline.py` | Speech-to-text for **Hindi / Punjabi / mixed** calls (with diarization + token timestamps). |
| **OpenAI** (`gpt-4o-mini`) | `app.py`, `engine.py` | Summary generation + rubric scoring (returns strict JSON). |
| **pyannote.audio** | `pyannote_pipeline.py` | Optional precise speaker diarization (the `/pyannote` route). |
| **torch / torchaudio** | pyannote + DeepFilter | ML runtime for diarization & denoise. |
| **soundfile** | `df_enhance_shim.py` | I/O shim so DeepFilter works on torchaudio 2.9+. |
| **requests** | `json_pipeline.py` | Download the recording from the CRM (follows the 302 → R2 presigned link). |
| **python-dotenv** | `engine.py`, `app.py` | Loads API keys from `.env`. |
| **HMAC / hashlib** | `json_pipeline.py` | Verify the webhook signature (currently disabled in the route). |

### Environment variables (`.env`)
- **Transcription/LLM keys:** `ELEVENLABS_API_KEY`, `SONIOX_API_KEY`, `OPENAI_API_KEY`
- **Diarization:** `HF_TOKEN` (HuggingFace, for pyannote)
- **Webhook security:** `AI_RECORDING_WEBHOOK_SECRET`, `AI_SERVICE_TOKEN`
- **Tunables:** `WHISPER_MODEL`, `WHISPER_DEVICE`, `WHISPER_COMPUTE_TYPE`, `WHISPER_ALLOWED_LANGS` (default `hi,pa,en`), `OPENAI_MODEL`, `OPENAI_SUMMARY_LANGUAGE`, `DF_PYTHON`, `PYANNOTE_MODEL`, `PYANNOTE_CHUNK_CONCURRENCY`, `AI_RECORDING_INSECURE_SSL`
- *(Present but unused by this service: `SARVAM_API_KEY`, `GEMINI_API_KEY`, `SHUNYALABS_API_KEY`.)*

---

## 4. How the App Starts Up

1. **`start_server.ps1`** is the intended launcher. It:
   - Finds the **venv** interpreter at `..\venv\Scripts\python.exe` (so the global Python with missing packages is never used).
   - Sets `FOR_DISABLE_CONSOLE_CTRL_HANDLER=1` (prevents an Intel-MKL crash on console close) and `PYTHONUNBUFFERED=1`.
   - Runs: `python -m uvicorn api:app --host 127.0.0.1 --port 8080`.

2. **Uvicorn imports `api.py`**, which at import time:
   - `from pyannote_pipeline import router as pyannote_router`
   - `from json_pipeline import router as json_router`
   - `import engine as E`, `import app as S`, `import time_pipeline as T`
   - Creates `app = FastAPI(...)` and **mounts the two routers** with `app.include_router(...)`. This is what makes `/detect-language/pyannote` and `/detect-language/json` live alongside `/detect-language`.
   - Creates the `uploads/` directory.

   > Importing `app as S` runs `app.py` top-to-bottom, which builds the OpenAI client once: `S._CLIENT = make_openai_client() if OPENAI_API_KEY else None`. Every pipeline reuses this single shared client.

3. **`@app.on_event("startup")`** in `api.py` calls `E.load_whisper_model()`, so the Whisper model is loaded into memory **before** the first request (and cached by `@lru_cache`).

---

## 5. The Core Engine — `engine.py`

This is the self-contained heart. Nothing here imports another project file, so the folder can be zipped and shipped standalone.

### 5.1 Audio preprocessing chain
Called as `E.preprocess(audio_file)` → returns `(processed_path, work_dir)`.

```
preprocess(audio_file, index)
  └─ copies the file into  TEMP_ROOT/f{index}_{stem}/raw/
  └─ prepare_audio(raw_dir, work_dir):
        _to_mono     →  mono/      (pydub: set_channels(1))
        _denoise     →  denoised/  (3-tier fallback, see below)
        _to_16khz    →  16khz/     (pydub: set_frame_rate(16000))
        _normalize   →  final/     (pydub.effects.normalize — loudness)
     returns the single .wav in final/
```

**`_denoise` is a 3-tier fallback** (each file, in order):
1. **DeepFilterNet** — `_deepfilter_denoise()` runs `df_enhance_shim.py` as a **subprocess** via `_df_python_cmd()` (`py -3.12` on Windows, or `$DF_PYTHON`). Best quality.
2. **ffmpeg `afftdn`** — `_ffmpeg_denoise()` light FFT denoise. No torch needed.
3. **Plain copy** — if both fail, the original passes through un-denoised so the pipeline never breaks.

### 5.2 Whisper language detection
`E.whisper_detect_language(audio_path)`:
- `load_whisper_model()` — `@lru_cache(maxsize=1)`, loads faster-whisper once.
- Decodes audio, then samples **up to three 30-second chunks** depending on duration:
  - `< 100 s`: start only
  - `100–200 s`: start + end
  - `> 200 s`: start + mid + end
- For each chunk, `model.detect_language(...)` returns probabilities. The result is **constrained to `WHISPER_ALLOWED_LANGS`** (`hi, pa, en`) so a short/noisy clip can't be mislabelled as e.g. Spanish.
- A **majority vote** across chunks picks `dominant`.
- Returns `{"dominant": ..., "parts": {...}, "votes": {...}}`.

### 5.3 Backend routing
- `engine.whisper_decision()` and **`app.backend_for_language()`** both encode the same rule: **`en` → `elevenlabs`, everything else → `soniox`**.

### 5.4 Transcription backends (plain, no timestamps)
- `transcribe_with_elevenlabs()` — calls `client.speech_to_text.convert(model_id="scribe_v2", diarize=True)`, walks the returned **words**, groups consecutive words by `speaker_id` into `speaker_N: text` lines.
- `transcribe_with_soniox()` — uploads the file, creates an async job, **waits**, fetches tokens, groups by speaker (Soniox is 1-indexed → shifted to `speaker_0`), then deletes the job/file.

### 5.5 OpenAI summary
- `make_openai_client()` builds an `OpenAI` client.
- `summarize(client, transcript, model)` → bullet-point summary in `OPENAI_SUMMARY_LANGUAGE`.

### 5.6 Helpers
- `preprocess()` / `cleanup()` manage the temp working directory.
- `list_audio_files()` enumerates audio in a folder (used by `auto.py`).

---

## 6. Rubrics & Scoring — `app.py`

`app.py` holds **all the QA intelligence** plus a second (optional) FastAPI app.

### 6.1 The three roles / rubrics
`RUBRICS = {"appointment", "dietitian", "doctor"}` — each entry has:
- a long **system prompt** (`APPOINTMENT_PROMPT`, `DIETITIAN_PROMPT`, `DOCTOR_PROMPT`, all built on `SHARED_RULES`),
- a **criteria list** (ids like `AP1..AP6`, `DT_B1..DT_B8`, `N1..N8` / `R1..R7`),
- a **score model** (`raw100` for appointment, `percent` for the others),
- **bands** (GREEN/AMBER/RED, or Strong/Solid/Needs work/Retrain),
- role extras: appointment **hard-lines** (`H1..H5` → instant RED), dietitian **SLA codes** + Track A/B, doctor **NEW vs REVISIT** + clinical-safety flag.

`MODES = ("appointment","dietitian","doctor")` and `ROLE_META` give labels/icons for the UI (`/modes`).

### 6.2 Transcript → segments
- `transcript_to_segments(transcript)` — parses `speaker_N: text` lines into `{speaker, startMs, endMs, text}` dicts, **preserving the literal diarized speaker labels** (the LLM is told to quote those labels verbatim as evidence).
- `speakers_in()` lists the distinct speakers.

### 6.3 The scoring call chain
```
score_transcript(client, model, role, transcript, counsellor_speaker)
  └─ transcript_to_segments()                 # text → segments
  └─ score_role(client, model, role, segments, counsellor_speaker)
        └─ run_llm_score()                     # builds prompt, calls OpenAI, parses JSON
        │     · system = rubric["prompt"]
        │     · user   = counsellor + segments(JSON) + criteria(JSON)
        │     · _extract_json() salvages JSON if the model adds stray text
        └─ _assemble()                         # maps AI scores → rows, totals, %, band
        └─ role-specific post-processing:
              appointment → hard-line check (any TRUE ⇒ band RED)
              dietitian   → SLA %, care-gate, guarantee flag, Track A/B
              doctor      → NEW/REVISIT filter, clinical-safety flag
```
- `_earned_points()` clamps each criterion's score to its scale (`points` or `ordinal2` → scaled to `maxScore`).
- `_build_evidence()` converts the model's `startMs/endMs` to seconds and keeps the verbatim quote.
- `overall_score(role, result)` extracts the single headline number (total / behaviourPercent / percent).
- Every result carries `needsReview` (true on hard-line/guarantee/low-confidence < 0.75) and an `insights` block.

### 6.4 The whole-file runner `run_full()`
Used by `app.py`'s own `/process` route (the *no-timestamps* path):
```
run_full(audio_file, mode, backend, client, ...)
  └─ _clean_audio()           # mono → (DeepFilter) → 16k → normalize
  └─ transcribe()             # engine-style backend dispatch
  └─ summarize()              # if want_summary
  └─ score_transcript()       # if want_scoring
  └─ returns {mode, backend, transcript, speakers, summary, scoring, overallScore, errors?}
```

### 6.5 `app.py` as its own service (optional)
Running `uvicorn app:app --port 8001` exposes `/`, `/modes`, `/backends`, and `POST /process`. The main service (`api.py`) does **not** use this app object — it imports the *functions* (`run_full`, `score_role`, `summarize`, `backend_for_language`, `RUBRICS`, `_CLIENT`, …) directly.

---

## 7. The Default Timestamped Pipeline — `time_pipeline.py`

This is the library the public routes actually use. Key function:

### `run_full_timed(audio_file, mode, backend, ..., processed_audio=None)`
```
run_full_timed(...)
  └─ E.preprocess()                 # only if processed_audio not passed in
  └─ transcribe_timed(processed, backend, language_code)
        elevenlabs → transcribe_elevenlabs_timed()   # walks `words`, keeps start/end ms
        soniox     → transcribe_soniox_timed()       # walks `tokens`, keeps start/end ms
     → returns timestamped segments [{speaker,startMs,endMs,text}]
  └─ _segments_to_transcript()      # "[hh:mm:ss.mmm - ...] speaker_0: text"
  └─ _segments_to_plain()           # "speaker_0: text"  (fed to summary/scoring)
  └─ S.summarize(S._CLIENT, plain)  # reuses app.py's shared OpenAI client
  └─ S.score_role(S._CLIENT, ..., segments, counsellor)
  └─ returns {mode, backend, method, transcript, segments, speakers, summary, scoring, overallScore}
```
**Why it exists:** Soniox/ElevenLabs already return per-word/token timing. This pipeline keeps that timing so scoring evidence has real `startTime/endTime` — **without** needing pyannote, torch, or chunking. It's the lightweight default.

> Note the filename is deliberately `time_pipeline.py`, **never `time.py`** (that would shadow the stdlib `time` module — which is why it's imported as `import time as _time`).

---

## 8. Entry Point #1 — File Upload (`api.py` → `/detect-language`)

**Request:** `POST /detect-language` with form-data `file=<audio>` (optional query `mode`, `summary`, `counsellor_speaker`).

```
detect_language(file, mode, summary, counsellor_speaker)        # api.py
 1. validate mode ∈ S.RUBRICS
 2. save upload → uploads/<name>
 3. E.preprocess(temp_file)            → (processed, work_dir)   # engine.py
 4. E.whisper_detect_language(processed)→ dominant language + confidence
 5. S.backend_for_language(lang)        → "elevenlabs" | "soniox"
 6. T.run_full_timed(temp_file, mode, backend,                  # time_pipeline.py
        processed_audio=processed, language_code=lang, ...)
 7. return JSON:  { detection: {...}, ...pipeline }
 finally: E.cleanup(work_dir); delete the upload
```
**Response shape:** a `detection` block on top (language_code, language_name, confidence, backend_selected, timestamps:"native"), then the full pipeline result (transcript, segments, speakers, summary, scoring, overallScore).

---

## 9. Entry Point #2 — CRM Webhook (`json_pipeline.py` → `/detect-language/json`)

For server-to-server use: the CRM doesn't upload bytes, it sends **JSON pointing at a recording URL**.

```
detect_language_json(payload: RecordingWebhook)                 # json_pipeline.py
 1. resolve_mode(payload.department)    # "online"→appointment, etc. (DEPARTMENT_TO_MODE)
 2. download_recording(recording_url, "call_<id>")
       · GET url with  Authorization: Bearer AI_SERVICE_TOKEN
       · CRM validates token → 302 → short-lived presigned R2 link
       · requests follows the redirect and DROPS the auth header on the
         cross-host hop (R2 rejects a second auth) → downloads the audio
       · guards against HTML/JSON error pages being saved as ".mp3"
       · picks extension from URL / final URL / Content-Type
 3. E.preprocess(temp_file)
 4. E.whisper_detect_language(processed) → lang + confidence
 5. S.backend_for_language(lang)         → backend
 6. T.run_full_timed(...)                # SAME pipeline as /detect-language
 7. return JSON: { call:{...}, detection:{...}, ...pipeline }
 finally: cleanup + delete file
```

**Two secrets (documented in the file header):**
- `AI_RECORDING_WEBHOOK_SECRET` — *incoming*: verify the `x-gleuhr-signature` HMAC-SHA256 of the raw body. `verify_signature()` implements it (constant-time compare), **but the route currently has this check disabled** — re-enable inside `detect_language_json` when needed.
- `AI_SERVICE_TOKEN` — *outgoing*: the Bearer token used to fetch the recording.

---

## 10. Entry Point #3 — Diarized (`pyannote_pipeline.py` → `/detect-language/pyannote`)

The most precise (and heaviest) path. Instead of trusting the STT vendor's
built-in diarization, it uses **pyannote** to find exact speaker turns, cuts the
audio into per-speaker clips, and transcribes them **in parallel**.

```
detect_language_pyannote(file, mode, summary, counsellor_speaker)   # pyannote_pipeline.py
 1. validate mode + audio extension
 2. save upload → uploads/<name>
 3. E.preprocess(temp_file)                  → (processed, work_dir)
 4. E.whisper_detect_language(processed)     → lang + confidence
 5. S.backend_for_language(lang)             → backend
 6. run_full_diarized(temp_file, mode, backend, processed_audio=processed, ...)
       └─ transcribe_diarized(processed, backend, lang):
             diarize_audio()           # pyannote → raw [{start,end,speaker}]
               · load_diarization_pipeline()  (@lru_cache; HF_TOKEN; CUDA if available)
               · _waveform_dict()  decodes via pydub → hands pyannote a waveform,
                 NOT a path, to dodge the broken torchcodec DLLs on Windows
             _merge_and_relabel()      # merge tiny gaps, relabel speaker_0/1/...
             _split_into_chunks()      # export per-turn .wav clips (padded)
             _transcribe_chunks_parallel()
               · ThreadPoolExecutor(max_workers=PYANNOTE_CHUNK_CONCURRENCY=6)
               · each chunk → S.transcribe_with_elevenlabs / _with_soniox
               · _strip_speaker_labels() (a chunk is ONE speaker)
               · stitch back into timestamped segments
       └─ summary + scoring (same S.summarize / S.score_role)
 7. return JSON: { detection:{...,diarizer:"pyannote"}, ...pipeline }
```

**Layered fallbacks (never crashes):** if pyannote isn't installed/configured, or
inference fails, or produces no chunks/empty text, `transcribe_diarized` falls
back to the **whole-file** transcription (`S.transcribe`) and tags `method` with
the reason (`fallback_no_diarization`, `fallback_no_chunks`, `fallback_error:...`).

---

## 11. The Denoiser Subprocess — `df_enhance_shim.py`

Not imported — invoked as `py -3.12 df_enhance_shim.py <input> -o <output_dir>`
from `engine._deepfilter_denoise()` / `app._clean_audio()`.

It solves two DeepFilterNet-on-modern-Python problems:
1. **torchaudio shim** — DeepFilter 0.5.6 calls `torchaudio.info/load/save`, removed in torchaudio 2.9+. The shim monkeypatches all three using `soundfile` **before** importing `df`.
2. **git lookup neutralized** — DeepFilter's startup logs a git commit hash; on a machine without `git` this raises `FileNotFoundError`. The shim stubs `get_git_root`/`get_commit_hash` to `None`.

Then: `init_df()` → `load_audio()` → `enhance()` → `save_audio(<stem>.wav)` into the output dir (matching the name the downstream 16 kHz / loudness steps expect).

---

## 12. The Batch CLI — `auto.py`

Independent of the web service. "Step 1 — language detection" over a folder:
```
python auto.py --input <folder> --output <folder> [--force]
  for each audio file:
     E.preprocess() → E.whisper_decision(E.whisper_detect_language())
     → E.build_detection_info() → write <stem>_detection.json
```
Useful for offline bulk routing decisions (which backend each file would use) without transcribing or scoring.

---

## 13. End-to-End Call Trace (the common case)

A Hindi appointment call uploaded to `/detect-language`:

1. `start_server.ps1` → uvicorn → `api:app` on :8080; startup loads Whisper.
2. `POST /detect-language?mode=appointment` with the audio file.
3. `api.detect_language()` saves it to `uploads/`.
4. `E.preprocess()` → mono → DeepFilter denoise (subprocess) → 16 kHz → normalize → cleaned `.wav`.
5. `E.whisper_detect_language()` samples 1–3 chunks, votes → `dominant="hi"`, confidence ~0.9.
6. `S.backend_for_language("hi")` → `"soniox"`.
7. `T.run_full_timed()`:
   - `transcribe_soniox_timed()` uploads, waits, returns timestamped segments.
   - `_segments_to_transcript()` builds the clocked transcript; `_segments_to_plain()` the plain one.
   - `S.summarize()` → bullet summary (OpenAI).
   - `S.score_role()` → `run_llm_score()` sends the appointment rubric + segments to OpenAI → strict JSON → `_assemble()` + hard-line check → `{score:{total,band,breakdown}, hardLines, insights, needsReview}`.
8. `api.py` returns `{ detection, mode, backend, method, transcript, segments, speakers, summary, scoring, overallScore }`.
9. `finally`: temp work dir cleaned, upload deleted.

---

## 14. Quick Function Index

| Function | File | Called by |
|----------|------|-----------|
| `preprocess`, `cleanup` | engine | all routes, time/json/pyannote pipelines, auto |
| `whisper_detect_language`, `load_whisper_model` | engine | all routes, auto |
| `backend_for_language` | app | all three routes |
| `run_full_timed` | time_pipeline | `/detect-language`, `/detect-language/json` |
| `run_full_diarized` → `transcribe_diarized` | pyannote_pipeline | `/detect-language/pyannote` |
| `run_full` | app | `/process` (app.py's own route) |
| `score_transcript` → `score_role` → `run_llm_score` → `_assemble` | app | every pipeline's scoring step |
| `summarize` | app / engine | every pipeline's summary step |
| `transcribe_with_elevenlabs` / `transcribe_with_soniox` | engine & app | plain transcription + pyannote chunks |
| `transcribe_*_timed` | time_pipeline | timed transcription |
| `download_recording`, `verify_signature`, `resolve_mode` | json_pipeline | `/detect-language/json` |
| `diarize_audio`, `_split_into_chunks`, `_transcribe_chunks_parallel` | pyannote_pipeline | diarized transcription |
| `main` (DeepFilter) | df_enhance_shim | engine/app via subprocess |

---

## 15. Running It

```powershell
# Recommended (uses the venv, sets the safe env flags):
.\start_server.ps1                       # → http://127.0.0.1:8080

# Manual equivalents:
uvicorn api:app --host 0.0.0.0 --port 8000        # full service
uvicorn app:app --host 0.0.0.0 --port 8001        # just the /process micro-service

# Swagger UI for trying endpoints:
#   http://127.0.0.1:8080/docs
```

**Endpoints recap**
- `POST /detect-language` — upload audio, get detection + timed transcript + summary + scoring.
- `POST /detect-language/json` — CRM webhook (recording URL), same pipeline.
- `POST /detect-language/pyannote` — upload audio, diarized (pyannote) variant.
- `GET /` `GET /modes` `GET /backends` `POST /process` — only on `app:app`.
