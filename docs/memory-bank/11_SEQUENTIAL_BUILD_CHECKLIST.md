# 11 — Sequential Build Checklist & Verification Gates

> **Usage:** Upload this file alongside `09_ACTIVE_STATUS_AND_DECISIONS.md` in every Architect chat. This is the strict, start-to-finish build order.

## The Gatekeeper Protocol (NON-NEGOTIABLE)
1. **Strict Sequential Order:** Complete **Phase N** completely before writing a single line of code for **Phase N+1**.
2. **Mandatory Verification Gate:** Every phase ends with a **Verification Gate**. Cursor must run the exact commands and confirm all checks pass. If anything fails, fix it *now*—never defer broken foundations to a later phase.
3. **State Sync:** Immediately after a phase passes its Verification Gate, check off the boxes below, update `09_ACTIVE_STATUS_AND_DECISIONS.md`, and make a clean Git commit.

---

## Phase 1: Repository Scaffold & Guardrails
**Depends on:** Nothing (Start here).
- [x] Initialize monorepo folder structure matching `06_ARCHITECTURE_AND_CONTRACTS.md` (`/backend`, `/frontend`, `/docs/memory-bank`, `/evals`).
- [x] Commit all Memory Bank files (`01` through `11`) into `/docs/memory-bank/`.
- [x] Create root `.cursorrules` referencing `06`, `07`, `10`, and `11`.
- [x] Create `/backend/requirements.txt` (FastAPI, Uvicorn, Pydantic v2, Presidio, spaCy, `en_core_web_sm`, Supabase, Langfuse, Pytest, httpx) and `/backend/Dockerfile` (slim Python image < 450 MB).
- [x] Create `.gitignore` and `.env.example` files for both `/backend` and `/frontend`.

**Verification Gate 1:**
* Folder tree matches `06_ARCHITECTURE_AND_CONTRACTS.md` 1:1.
* `python -m pip install -r backend/requirements.txt` succeeds locally with zero dependency conflicts.
* `git status` confirms no `.env` secrets are tracked.

---

## Phase 2: Supabase Database & Atomic Budget RPC
**Depends on:** Phase 1 complete.
- [ ] Create Supabase Free project (no credit card).
- [ ] Run SQL migration creating `health_check` (1 row, RLS public read-only `SELECT`), `tenant_budgets`, and `audit_logs` matching `06_ARCHITECTURE_AND_CONTRACTS.md`.
- [ ] Create atomic Postgres RPC function `reserve_budget(p_tenant_id text, p_amount numeric) returns boolean`.
- [ ] Seed `demo-org` row in `tenant_budgets` with a test limit (e.g., `$0.05`).

**Verification Gate 2:**
* Calling `SELECT * FROM health_check` via Supabase REST API with the anon key returns `200 OK` (and `INSERT`/`DELETE` is rejected by RLS).
* Calling `reserve_budget('demo-org', 0.03)` twice in SQL Editor returns `true` the first time and `false` the second time without exceeding `$0.05`.

---

## Phase 3: FastAPI Core, Lifespan Singleton & Mock LLM
**Depends on:** Phase 2 complete.
- [ ] Implement `backend/app/config.py` (Pydantic Settings) and `backend/app/schemas.py` (exact request/response/SSE models from `06`).
- [ ] Implement `backend/app/providers/mock_llm.py` (deterministic streaming Mock LLM supporting simulated `429` errors and chunk splits).
- [ ] Implement `backend/app/main.py` with FastAPI `lifespan` that loads Presidio `AnalyzerEngine` (`en_core_web_sm`) **once** at startup and registers a shutdown hook.
- [ ] Implement lightweight `GET /health` returning `{"status": "ok", "presidio_loaded": true, "mode": "mock|live"}`.

**Verification Gate 3:**
* Boot server with `USE_MOCK_LLM=true uvicorn app.main:app` and confirm startup completes cleanly.
* `curl http://localhost:8000/health` returns `200 OK` with `"presidio_loaded": true`.
* `pytest backend/tests/test_health.py` passes.

---

## Phase 4: PII Firewall Middleware (Fail-Closed & Streaming Buffer)
**Depends on:** Phase 3 complete.
- [ ] Implement `backend/app/middleware/pii_firewall.py`:
  * 4-layer inspection (custom regex/Luhn for SSN/CC/API keys, Presidio `en_core_web_sm`, company deny-list, tech allow-list).
  * Offload CPU-bound Presidio calls via `await asyncio.to_thread(...)` wrapped in spaCy `nlp.memory_zone()`.
  * Reversible `<ENTITY_N>` placeholder vault + 4-tier classification (`Public`, `Internal`, `Confidential`, `Restricted`).
  * **Fail-closed** exception handler (blocks request on scanner error/timeout).
  * Bounded sliding lookbehind buffer for SSE streaming rehydration/scanning.
- [ ] Write Pytest suite `backend/tests/test_pii_firewall.py` covering: fake SSN/CC/API-key redaction, chunk-boundary split leak, fail-closed crash, and 500-error log hygiene (assert zero raw PII in logs).

**Verification Gate 4:**
* `pytest backend/tests/test_pii_firewall.py` passes 100%.
* Forced exception test proves raw fake SSN never appears in stdout or error responses.

---

## Phase 5: Context Compression Middleware (Caveman-Inspired)
**Depends on:** Phase 4 complete (must run *after* PII redaction).
- [ ] Implement `backend/app/middleware/compressor.py`:
  * Duplicate chunk/tool-output folding into recoverable hash pointers (`[Folded: identical to turn X, hash #...]`).
  * Immutable token protection: never alter `<ENTITY_N>` placeholders and never compress the user's core prompt.
  * Opt-in compact Terse Mode (~150-token system rule with Auto-Clarity override) + live break-even token calculation (`Net Tokens Saved = Output Saved - Rule Overhead`).
- [ ] Write Pytest suite `backend/tests/test_compressor.py`.

**Verification Gate 5:**
* `pytest backend/tests/test_compressor.py` passes 100%.
* Test confirms `<PERSON_1>` survives compression untouched and rehydrates accurately.

---

## Phase 6: Budget Lock, Loop-Breaker & 2-Step Gemini Router
**Depends on:** Phases 2 & 3 complete.
- [ ] Implement `backend/app/services/supabase_client.py` (atomic `reserve_budget` RPC, post-stream reconciliation, async `audit_logs` insert, and `/v1/metrics/summary` query).
- [ ] Implement `backend/app/services/telemetry.py` (async Langfuse helper + explicit `flush()` on shutdown and background task end).
- [ ] Implement `backend/app/middleware/budget.py` (loop-breaker + atomic reserve-and-reconcile + early-disconnect fallback tokenizer).
- [ ] Implement `backend/app/providers/gemini.py` (Google AI Studio streaming client for `gemini-3.8-flash` and `gemini-flash-lite`).
- [ ] Implement `backend/app/middleware/router.py` (2-step heuristic + intent router, asymmetric default-to-stronger rule, automatic `429` failover from `3.8-flash` to `flash-lite`).
- [ ] Write Pytest suite `backend/tests/test_budget_and_router.py` (including 10-request concurrent race-condition test and `429` failover test using Mock LLM).

**Verification Gate 6:**
* `pytest backend/tests/test_budget_and_router.py` passes 100%.
* 10 concurrent requests against a tight budget result in **zero** budget overshoot.

---

## Phase 7: Full Gateway Pipeline & Automated CI/CD
**Depends on:** Phases 4, 5, and 6 complete.
- [ ] Wire `POST /v1/gateway/chat` in exact immutable pipeline order from `06_ARCHITECTURE_AND_CONTRACTS.md` (streaming typed SSE events: `metadata`, `token`, `metrics`, `error`).
- [ ] Wire `GET /v1/metrics/summary` and `POST /v1/demo/reset-budget`.
- [ ] Create `evals/promptfooconfig.yaml` with deterministic, zero-LLM assertions (`contains`, `not-contains`, `is-json`) against Mock LLM.
- [ ] Create `.github/workflows/ci.yml` running `pytest` + booting FastAPI (`USE_MOCK_LLM=true`) + waiting for `/health` + running `npx promptfoo eval`.

**Verification Gate 7:**
* Full `pytest backend/tests/` passes 100%.
* Local `npx promptfoo eval` passes 100% with zero Gemini API calls.
* GitHub Actions CI turns green on push to `main`.

---

## Phase 8: Next.js Frontend (Anti-Slop UI & Live Playground)
**Depends on:** Phase 7 complete (API & SSE contracts frozen and verified).
- [ ] Initialize Next.js (App Router) + Tailwind CSS + Recharts inside `/frontend` following `02_UI_UX_AND_DEMO_STORY.md` and `10_AI_BEHAVIOR_AND_UI_DESIGN_RULES.md` (zero purple gradients, zero ✨ emojis, crisp infrastructure aesthetic).
- [ ] Implement silent `GET /health` wake-up ping on mount + live header status pill (`Waking up free-tier gateway...` → `Gateway Ready`).
- [ ] Build Split-Screen Live Playground:
  * Input panel + 5 one-click demo preset buttons + Role/Terse/PII toggles + Reset Budget button.
  * Center X-Ray Inspector (Redaction Diff, Classification Badge, Routing/Failover Badge, Compression Break-Even Meter).
  * Right Rehydrated SSE Output stream (locked scroll height, `tabular-nums` counters).
- [ ] Build Bottom FinOps & Security Dashboard (Recharts) powered strictly by `GET /v1/metrics/summary` (Supabase).
- [ ] Create `frontend/app/api/keep-alive/route.ts` and `frontend/vercel.json` (daily read-only Supabase ping).

**Verification Gate 8:**
* `npm run build` in `/frontend` completes with zero TypeScript or ESLint errors.
* End-to-end local test: all 5 one-click demo presets work live against FastAPI, SSE streams cleanly without layout shift, and Recharts updates from real Supabase rows.

---

## Phase 9: Production Deployment & Permanent Keep-Alive
**Depends on:** Phase 8 complete.
- [ ] Deploy `/backend` to **Render Free** (verify Docker image < 450 MB and runtime RAM stays well under 512 MB).
- [ ] Deploy `/frontend` to **Vercel Hobby** with `NEXT_PUBLIC_GATEWAY_URL` pointing to Render.
- [ ] Set `USE_MOCK_LLM=false` and add `GEMINI_API_KEY` on Render.
- [ ] Verify Vercel Cron Jobs tab shows `/api/keep-alive` scheduled daily and test it manually (`200 OK`).
- [ ] Run a small local batch of live Gemini red-team evals to record real benchmark numbers for `README.md`.

**Verification Gate 9 (Final Ship Check):**
* Open live `.vercel.app` URL in an incognito browser: cold-start status pill transitions to `Gateway Ready`.
* Run all 5 one-click presets live on production: PII redaction, Terse Mode savings, `429` failover, and Budget Cap all work with zero console errors.
* Confirm Langfuse receives flushed traces and Supabase `audit_logs` contains **zero** raw PII.