# HireGenei — Production SaaS Roadmap

> **Status:** Proposal for review. No code has been changed.
> **Target stack:** Lean / low-cost (Supabase + Upstash + Render + Vercel).
> **Email scope:** Draft-only (data model kept extensible for future "send").
> **Author:** Architecture review, 2026-06-25.

---

## 0. TL;DR

HireGenei today is a **working prototype**, not a SaaS. It has real product value
(resume analysis, live job scraping, AI match + cold-email drafting, RAG chat) but
**no users, no database, no billing**, and all state lives in an in-memory dict
capped at **10 sessions** that is wiped on every restart.

This document is the plan to turn it into a real, multi-tenant, billable SaaS on a
**lean budget (~$0–50/mo to start)**, in **three phases**:

| Phase | Theme | Outcome |
|-------|-------|---------|
| **1** | Foundation | Accounts, Postgres, Stripe billing, persistent storage → a real (small) SaaS |
| **2** | Scale & reliability | Redis, job queue, rate limits, jobs-data strategy, observability |
| **3** | Hardening & compliance | Security, privacy/legal, frontend hardening, CI/CD + tests, API versioning |

---

## 1. ⚠️ Do this first (before any feature work)

1. **Rotate the leaked keys.** `backend/.env` contains live `GROQ_API_KEY` and
   `HF_TOKEN` in plaintext. Revoke + reissue both. They must never live in a
   committed file again.
2. **Move all secrets to platform env / a secret store** (Supabase + Render env
   vars). Add `.env` to `.gitignore` for real (the sandbox has no git, but the
   deploy repos do).
3. **Confirm the jobs-data legal posture** (see §7) — it shapes everything you can
   sell.

---

## 2. Current-state snapshot (what we're migrating from)

### Backend (FastAPI)
| Concern | Today | Problem for SaaS |
|---|---|---|
| State | In-memory `OrderedDict`, max 10 sessions, LRU eviction (`utils/vectorstore.py`) | Lost on restart; 11th user evicts 1st; can't scale to >1 instance |
| Auth | None | Anyone can call anything |
| Billing | None | No revenue |
| Vector store | In-process ChromaDB | Dies with the process; not shared across workers |
| Resume files | Temp file, deleted after vector build | No history, no re-analysis |
| Background work | FastAPI `BackgroundTasks` (in-process) | No retries; dies with worker |
| Jobs data | Direct LinkedIn HTML scrape (`job_service.py`) | ToS violation, fragile, IP-ban risk |
| CORS | Defaults to `*` | Wide open |
| Config | `Settings` reads `.env` | Secrets in repo |
| Tests | None | No safety net |

### Frontend (Next.js 16 / React 19 / Tailwind 4)
| Concern | Today | Problem |
|---|---|---|
| Build | `ignoreBuildErrors: true`, `images.unoptimized` (`next.config.mjs`) | Ships broken types; slow images |
| Auth | None | No gated routes / per-user data |
| State | `RolesProvider` context only | No user/session concept |
| API base | Hardcoded Render URL fallback (`lib/api.ts`) | Fine, but needs env discipline |

---

## 3. Target architecture (lean stack)

```
                          ┌─────────────────────────────┐
                          │          Users              │
                          └──────────────┬──────────────┘
                                         │ HTTPS
                          ┌──────────────▼──────────────┐
                          │   Vercel — Next.js frontend  │
                          │   (SSR + auth-gated routes)  │
                          └──────────────┬──────────────┘
                                         │ /api/v1  (JWT in header)
                          ┌──────────────▼──────────────┐
                          │   Render — FastAPI (stateless)│
                          │   app servers behind LB       │
                          └───┬─────────┬─────────┬───────┘
                              │         │         │
        ┌─────────────────────┘         │         └────────────────────┐
        │                               │                              │
┌───────▼────────┐          ┌───────────▼──────────┐        ┌──────────▼─────────┐
│  Supabase      │          │  Upstash Redis        │        │  Render Worker      │
│  • Postgres    │          │  • cache / sessions   │        │  (Arq queue cons.)  │
│  • Auth (JWT)  │          │  • rate-limit counters│        │  • vector builds    │
│  • Storage(S3) │          │  • job queue broker   │◄───────┤  • scrape jobs      │
│  • pgvector    │          └───────────────────────┘        │  • email drafting   │
└────────────────┘                                           └─────────┬──────────┘
        ▲                                                              │
        │                                                   ┌──────────▼─────────┐
        │ webhooks                                          │  External APIs      │
┌───────┴────────┐                                          │  • Groq (LLM)       │
│  Stripe        │                                          │  • HF (embeddings)  │
│  • plans/usage │                                          │  • Jobs data (§7)   │
└────────────────┘                                          └─────────────────────┘
```

**Why this stack (lean rationale):**
- **Supabase** = Postgres + Auth + Object Storage + **pgvector** in one managed
  service. Replaces *four* of our gaps (DB, auth, file storage, vector store) for a
  free tier → ~$25/mo. Biggest single win.
- **Upstash Redis** = serverless Redis, pay-per-request, free tier. Powers cache,
  rate-limit counters, and the job queue broker.
- **Render** = keep the FastAPI backend where it already runs; add one **worker**
  service for the queue. **Vercel** = keep the frontend where it already runs.
- **Arq** (not Celery) = lightweight async Redis queue that fits FastAPI's async
  model with far less ceremony than Celery.

---

## 4. Database schema (Postgres / Supabase)

Supabase Auth owns `auth.users`. Our app tables live in `public` and reference it.
Row-Level Security (RLS) enforces per-user isolation at the DB layer.

```sql
-- Profile / plan, 1:1 with auth.users
profiles
  id              uuid  PK  REFERENCES auth.users(id)
  email           text
  full_name       text
  plan            text  DEFAULT 'free'      -- free | pro | ...
  stripe_customer_id text
  created_at      timestamptz DEFAULT now()

-- Billing (mirrors Stripe; Stripe is source of truth)
subscriptions
  id                 uuid PK
  user_id            uuid REFERENCES profiles(id)
  stripe_sub_id      text
  status             text          -- trialing | active | past_due | canceled
  price_id           text
  current_period_end timestamptz
  created_at         timestamptz DEFAULT now()

-- Uploaded resumes (file in Supabase Storage; metadata here)
resumes
  id            uuid PK
  user_id       uuid REFERENCES profiles(id)
  storage_path  text          -- bucket key for the PDF
  filename      text
  skills        jsonb         -- replaces in-memory "skills"
  roles         jsonb         -- replaces in-memory "roles"
  resume_text   text          -- replaces in-memory "resume_text"
  score         int
  vector_status text DEFAULT 'pending'  -- pending | ready | failed
  created_at    timestamptz DEFAULT now()

-- pgvector chunks (replaces in-process ChromaDB)
resume_chunks
  id          bigserial PK
  resume_id   uuid REFERENCES resumes(id) ON DELETE CASCADE
  content     text
  embedding   vector(384)     -- HF all-MiniLM dim; index with ivfflat/hnsw

-- Saved job searches + results
job_searches
  id          uuid PK
  user_id     uuid REFERENCES profiles(id)
  params      jsonb           -- roles, cities, filters
  created_at  timestamptz DEFAULT now()

jobs
  id          uuid PK
  search_id   uuid REFERENCES job_searches(id) ON DELETE CASCADE
  title text  company text  location text  link text
  created_at  timestamptz DEFAULT now()

-- Match + drafted email per job (draft-only today; "send" fields reserved)
job_matches
  id            uuid PK
  user_id       uuid REFERENCES profiles(id)
  resume_id     uuid REFERENCES resumes(id)
  job_link      text
  score         int
  matched_skills jsonb  missing_skills jsonb  summary text
  contact       jsonb           -- emails/phones/source/confidence
  email_subject text  email_body text  email_to text
  -- reserved for future "send" feature (kept null for now):
  sent_at       timestamptz
  send_status   text
  created_at    timestamptz DEFAULT now()

-- Metering for plan limits / usage-based billing
usage_events
  id          bigserial PK
  user_id     uuid REFERENCES profiles(id)
  kind        text            -- resume_upload | job_scrape | match | chat | email_draft
  cost_units  int DEFAULT 1
  created_at  timestamptz DEFAULT now()
```

**RLS rule (applies to every user table):** `user_id = auth.uid()`. This makes
multi-tenancy enforced by Postgres, not just app code.

**Migration mapping (in-memory → DB):**
| Today (`_SESSIONS[session_id]`) | Becomes |
|---|---|
| `skills`, `roles`, `resume_text`, `score` | `resumes` row columns |
| `vectorstore` (Chroma) | `resume_chunks` (pgvector) |
| `session_id` (uuid) | `resumes.id`, scoped to `user_id` |
| LRU cap of 10 | Gone — unlimited, per-user, persistent |

---

## 5. API surface (versioned → `/api/v1`)

Auth via Supabase JWT in `Authorization: Bearer <token>`. Every route resolves
`user_id` from the token; no more anonymous `session_id` passed by the client.

```
AUTH (handled by Supabase client SDK on the frontend; backend just verifies JWT)
  POST   /api/v1/auth/*            → mostly Supabase-managed

RESUME
  POST   /api/v1/resumes           upload PDF → resume row + async vector build
  GET    /api/v1/resumes           list my resumes
  GET    /api/v1/resumes/{id}      details + vector_status
  DELETE /api/v1/resumes/{id}      delete (file + chunks + row) — GDPR

JOBS
  POST   /api/v1/job-searches      run a scrape (streamed NDJSON, as today)
  GET    /api/v1/job-searches      my search history
  POST   /api/v1/matches           match a job vs a resume (streamed: jd→score→contact→email)
  GET    /api/v1/matches           my saved matches + drafted emails

CHAT
  POST   /api/v1/chat              RAG over a resume_id (or general mode)

BILLING
  POST   /api/v1/billing/checkout  create Stripe Checkout session
  POST   /api/v1/billing/portal    Stripe customer portal link
  POST   /api/v1/webhooks/stripe   Stripe webhook (verify signature!)

ACCOUNT
  GET    /api/v1/me                profile + plan + usage this period
  DELETE /api/v1/me                delete account + all data (GDPR)

OPS
  GET    /health                   liveness (exists today)
```

Cross-cutting: consistent error envelope `{error: {code, message}}`, pagination on
list endpoints, per-user **rate limiting** + **plan-limit checks** as middleware,
**idempotency keys** on billing routes.

---

## 6. Auth & billing flows

### Auth (Supabase)
```
Frontend (supabase-js) ──signup/login──▶ Supabase Auth ──issues JWT──▶ Frontend
Frontend ──Bearer JWT──▶ FastAPI ──verify JWT (JWKS)──▶ user_id ──RLS──▶ Postgres
```
- Email/password + Google OAuth, email verification, password reset — all built into
  Supabase. We mostly **verify** tokens on the backend.
- On first login, a `profiles` row is created (DB trigger or first-request upsert).

### Billing (Stripe)
```
User clicks Upgrade
  → POST /billing/checkout → Stripe Checkout → user pays
  → Stripe fires webhook (checkout.session.completed, customer.subscription.updated)
  → /webhooks/stripe verifies signature → upserts subscriptions + profiles.plan
Plan gates: middleware checks plan + usage_events before allowing metered actions.
```
- **Free tier** (e.g. N resumes, N scrapes/mo, N matches) → drives upgrade.
- **Pro tier** (monthly) → higher/unlimited limits.
- Stripe is the source of truth; our DB mirrors it via webhooks (never trust the
  client).

---

## 7. The jobs-data strategy (the biggest product risk)

`job_service.py` scrapes LinkedIn HTML directly. For a **paid** product this is the
single biggest liability:
- Violates LinkedIn ToS; `hiQ v. LinkedIn` notwithstanding, you're exposed.
- Fragile: breaks on any markup change; you already swallow `429`s and cap to 1 page.
- At scale, the server IP gets blocked — your paying users see "no jobs found."

**Options (pick before scaling):**
| Option | Cost | Risk | Notes |
|---|---|---|---|
| **A. Official/licensed jobs API** (e.g. an aggregator/job-board API) | $$ | Low | Most defensible for a paid product. Recommended target. |
| **B. Managed scraping API** (proxy + parsing as a service) | $$ | Medium | Offloads IP-ban/maintenance; still ToS-grey. |
| **C. Self-host scraping infra** (rotating proxies + headless) | $ + ops | High | Cheapest cash, highest legal + ops burden. |
| **D. Keep direct scraping** | $0 | **High** | Fine for a demo; **not** for a billed SaaS. |

**Recommendation:** ship Phase 1 on the current scraper (clearly "beta"), but
**before charging at scale**, move to **A** (or B as a bridge). Budget for it.

---

## 8. Phased plan (concrete tasks)

### Phase 1 — Foundation  *(target: a real, billable SaaS)*
- [ ] Rotate + relocate secrets (§1).
- [ ] Stand up Supabase project (Postgres + Auth + Storage + pgvector).
- [ ] Create schema (§4) via Alembic-style migrations; enable RLS.
- [ ] Backend: JWT verification middleware; derive `user_id`; drop anonymous `session_id`.
- [ ] Replace `utils/vectorstore.py` in-memory dict → DB reads/writes (`resumes`, `resume_chunks`).
- [ ] Resume upload → Supabase Storage; vector build writes pgvector chunks.
- [ ] Chat/match/email services read resume state from DB, scoped to user.
- [ ] Frontend: Supabase auth UI (login/signup/Google), auth-gated routes, attach JWT to API calls.
- [ ] Stripe: products/prices, Checkout, customer portal, webhook handler, plan gating.
- [ ] Usage metering (`usage_events`) + free-tier limits.

### Phase 2 — Scale & reliability
- [ ] Upstash Redis: cache + rate-limit counters + Arq broker.
- [ ] Move vector builds / scrapes / email drafting to **Arq worker** (Render worker service) with retries.
- [ ] Per-user + per-IP rate limiting; LLM cost caps + response caching.
- [ ] Jobs-data: integrate Option A/B (§7).
- [ ] Observability: Sentry (errors), structured logs, uptime + alerting.
- [ ] Make app servers fully stateless → scale to N instances.

### Phase 3 — Hardening & compliance
- [ ] Security: lock CORS to known origins, security headers, PDF validation (size/type/scan), request limits.
- [ ] Privacy/legal: Privacy Policy, ToS, data-retention + deletion, consent banner (resumes = PII; GDPR/CCPA).
- [ ] Frontend: remove `ignoreBuildErrors`, enable image optimization, error boundaries, loading/empty states, SEO.
- [ ] CI/CD: test suite (pytest + Playwright), GitHub Actions, staging vs prod envs, DB migration gate.
- [ ] API maturity: `/api/v1`, pagination, error envelope, idempotency.

---

## 9. Lean cost estimate (early stage)

| Service | Free tier | Paid (when you grow) |
|---|---|---|
| Supabase (DB+Auth+Storage+pgvector) | $0 | ~$25/mo (Pro) |
| Upstash Redis | $0 (pay-per-req) | usage-based, low |
| Render (web + worker) | $0–7/mo each | scales with instances |
| Vercel (frontend) | $0 (Hobby) | $20/mo (Pro) |
| Stripe | % per transaction | — |
| Groq / HF | usage-based | metered to users |
| Jobs API (Phase 2) | — | the main variable cost |
| Sentry | $0 (Dev) | scales |
| **Start** | **~$0–15/mo** | **~$70–120/mo at modest scale** |

---

## 10. Open decisions for you

1. **Jobs data (§7)** — when do we budget for a licensed API? This caps how hard we
   can market the scraping feature.
2. **Pricing/tiers** — what does free vs. pro include (resume count, scrapes/mo,
   matches/mo, chat volume)? Drives the metering limits.
3. **Branding** — `gleuhr.com` vs. HireGenei: which domain/brand ships?
4. **Region/compliance** — primarily India, US, EU? Determines GDPR vs. CCPA priority.

---

*Next step: review this doc. Tell me which phase to start, and I'll begin with
migrations + schema (Phase 1) — still incrementally, file by file, in the sandbox.*
