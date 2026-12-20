# 03 — $0 Stack, Deployment & Limits

> **Usage:** Upload this file whenever configuring hosting, environment variables, dependencies, or deployment pipelines.

## 1. Verified $0.00 Stack (Zero Credit Cards Anywhere)

| Layer | Approved Tool | Hard Free-Tier Limit | Key Implementation Note |
| :--- | :--- | :--- | :--- |
| **Frontend + Cron** | **Vercel (Hobby)** | 1M invocations/mo, 120s proxy timeout, 100 daily crons | Hosts Next.js UI + daily `/api/keep-alive` cron for Supabase. |
| **Backend Proxy** | **Render (Free)** | 750 hrs/mo, **512 MB RAM**, 5 GB bandwidth | Spins down after 15 min idle (~50–60s cold start). Must stay under 512 MB RAM. |
| **Database & Locks** | **Supabase (Free)** | 2 projects, **500 MB DB**, 5 GB egress | Auto-pauses after 7 days idle. Kept awake by Vercel daily read-only cron. |
| **LLM Provider** | **Google AI Studio (Gemini Free)** | `gemini-3.8-flash` (**5 RPM**), `gemini-flash-lite` (**15 RPM**) | Limits are **per project**, reset midnight PT. Never send real personal data. |
| **Trace Viewer** | **Langfuse (Hobby)** | 50,000 units/mo, **30-day** data window | Debug traces only. Never power UI charts from Langfuse API (100 req/day cap). |
| **Backend Libs** | FastAPI, Uvicorn, Pydantic v2, Presidio, spaCy (`en_core_web_sm`) | Open-source ($0) | `en_core_web_sm` (~12 MB) keeps Docker image < 450 MB and RAM < 512 MB. |
| **Frontend Libs** | Next.js (App Router), Tailwind CSS, Recharts | Open-source ($0) | Lightweight client bundle. |
| **CI/CD & Evals** | Public GitHub Repo, GitHub Actions, Pytest, Promptfoo | Unlimited free CI on public repos | Must use Mock LLM in CI to avoid Gemini `429` limits. |

## 2. Explicitly Excluded Tools (Do Not Suggest)
* **Groq** (tight 100 RPD cap — dropped).
* **OpenRouter** (free models frequently fail/queue — dropped).
* **OpenAI API / Anthropic API** (consumer ChatGPT/Claude subscriptions do **not** include API credits).
* **AWS / Azure / Google Cloud Platform (GCP)** (require credit cards and risk surprise Artifact Registry/egress bills).

## 3. Environment Variables Reference
* **Backend (Render):** `GEMINI_API_KEY`, `SUPABASE_URL`, `SUPABASE_SERVICE_ROLE_KEY`, `LANGFUSE_PUBLIC_KEY`, `LANGFUSE_SECRET_KEY`, `LANGFUSE_HOST`, `USE_MOCK_LLM` (`false` in prod, `true` in CI), `ALLOWED_ORIGINS`.
* **Frontend (Vercel):** `NEXT_PUBLIC_GATEWAY_URL`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `CRON_SECRET`.