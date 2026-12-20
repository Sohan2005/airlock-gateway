# 06 — Architecture, Schema & API Contracts

> **Usage:** Upload this file to every Architect chat to prevent folder drift, schema mismatches, or broken JSON contracts between FastAPI and Next.js.

## 1. Exact Request Pipeline Order (Immutable)
Every `POST /v1/gateway/chat` request executes in this exact sequence:
1. **Ingress & Validation** (Pydantic v2 schema; attach `request_id`, `tenant_id`, `role`).
2. **PII & Secret Firewall (Fail-Closed)** — Run Presidio + custom regex/deny-list in `asyncio.to_thread()`.
   * If `Restricted` → immediately return `403 Blocked` + async audit log.
   * If `Confidential` → replace with indexed `<ENTITY_N>` placeholders and store ephemeral vault in request state.
3. **Context Compression Middleware** — Fold duplicate history/RAG chunks into recoverable hash pointers (protecting `<ENTITY_N>` tokens; never compressing the user's core prompt). Optionally append compact ~150-token Terse Mode rule.
4. **Loop-Breaker & Atomic Budget Reserve** — Check recent prompt hash for runaway loops; call Supabase RPC `reserve_budget(tenant_id, estimated_cost)`. Reject with `402 Budget Exceeded` if cap hit.
5. **2-Step Model Router** — Fast rules + semantic/intent check → pick `gemini-flash-lite` (cheap) or `gemini-3.8-flash` (smart). On HTTP `429` from `3.8-flash`, automatically fail over to `gemini-flash-lite`.
6. **SSE Streaming & Rehydration** — Stream chunks through sliding lookbehind buffer, rehydrate `<ENTITY_N>` placeholders, emit typed SSE events to Next.js.
7. **Async Reconciliation & Audit (`finally` / `BackgroundTasks`)** — Reconcile exact token cost (using fallback tokenizer if client disconnected early), write redacted audit log to Supabase, and flush Langfuse trace.

## 2. Locked Repository Folder Tree
```text
airlock-gateway/
├── docs/memory-bank/              # 01 through 09 .md files
├── backend/                       # FastAPI (Deployed on Render Free)
│   ├── app/
│   │   ├── main.py                # FastAPI app + lifespan (load Presidio once, flush Langfuse)
│   │   ├── config.py              # Pydantic Settings (env vars)
│   │   ├── schemas.py             # Request/Response/SSE Pydantic models
│   │   ├── middleware/
│   │   │   ├── pii_firewall.py    # Presidio + custom regex + reversible vault + fail-closed
│   │   │   ├── compressor.py      # Duplicate chunk folding + compact Terse Mode
│   │   │   ├── budget.py          # Loop-breaker + Supabase atomic reserve/reconcile
│   │   │   └── router.py          # 2-step Gemini router + 429 failover
│   │   ├── providers/
│   │   │   ├── gemini.py          # Google AI Studio streaming client
│   │   │   └── mock_llm.py        # Deterministic $0 Mock LLM for CI/CD & Pytest
│   │   └── services/
│   │       ├── supabase_client.py # DB reads/writes + RPC calls
│   │       └── telemetry.py       # Async Langfuse helper
│   ├── tests/                     # Pytest suite (uses mock_llm.py)
│   ├── Dockerfile                 # Slim Python image (< 450 MB, en_core_web_sm)
│   └── requirements.txt
├── frontend/                      # Next.js App Router (Deployed on Vercel Hobby)
│   ├── app/
│   │   ├── page.tsx               # Split-screen Playground + FinOps Dashboard
│   │   └── api/keep-alive/route.ts# Vercel daily cron -> read-only Supabase ping
│   ├── components/                # Playground, RedactionDiff, FinOpsCharts, StatusPill
│   └── vercel.json                # Daily cron schedule
└── evals/
    └── promptfooconfig.yaml       # Deterministic security & redaction evals
```

## 3. Locked Supabase PostgreSQL Schema
* `health_check`: `id (int primary key)`, `status (text)` — 1 row, RLS allows public `SELECT` only.
* `tenant_budgets`: `tenant_id (text primary key)`, `budget_limit_usd (numeric)`, `current_spend_usd (numeric)`, `updated_at (timestamptz)`.
* `audit_logs`: `id (uuid primary key)`, `request_id (text)`, `tenant_id (text)`, `role (text)`, `classification (text)`, `action_taken (text)`, `entities_detected (jsonb)`, `model_used (text)`, `failover_triggered (boolean)`, `input_tokens (int)`, `output_tokens (int)`, `tokens_saved (int)`, `cost_usd (numeric)`, `latency_ms (int)`, `sanitized_preview (text)`, `created_at (timestamptz)`.
* **Atomic RPC Function:** `reserve_budget(p_tenant_id text, p_amount numeric) returns boolean` — executes atomic `UPDATE tenant_budgets SET current_spend_usd = current_spend_usd + p_amount WHERE tenant_id = p_tenant_id AND current_spend_usd + p_amount <= budget_limit_usd`.

## 4. Locked API & SSE Contracts
* **`GET /health`** → `{"status": "ok", "presidio_loaded": true, "mode": "live|mock"}`
* **`POST /v1/gateway/chat`**
  * *Request JSON:* `{"tenant_id": "demo-org", "role": "engineering", "prompt": "...", "context_chunks": ["..."], "terse_mode": false}`
  * *SSE Event Types:*
    * `event: metadata` → `{"request_id", "classification", "action", "sanitized_prompt", "entities", "model_used", "failover_triggered", "folded_tokens"}`
    * `event: token` → `{"delta": "..."}`
    * `event: metrics` → `{"input_tokens", "output_tokens", "cost_usd", "net_tokens_saved", "latency_ms"}`
    * `event: error` → `{"code": "BLOCKED_RESTRICTED|BUDGET_EXCEEDED|LOOP_DETECTED|SCANNER_FAIL_CLOSED", "message": "..."}`
* **`GET /v1/metrics/summary`** → Aggregated Supabase stats for Recharts.
* **`POST /v1/demo/reset-budget`** → Resets `demo-org` spend to `0.0` for live recruiter testing.