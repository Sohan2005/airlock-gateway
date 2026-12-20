# 07 — Hard Guardrails (NEVER DO)

> **Usage:** Upload this file to every Architect chat and reference it in `.cursorrules`. These are non-negotiable red lines.

1. **NEVER** suggest or add paid services, credit-card-gated cloud platforms (AWS, Azure, GCP), OpenAI API, Anthropic API, Groq, or OpenRouter.
2. **NEVER** install or load `en_core_web_lg` or heavy transformer NER models—Render Free is strictly capped at **512 MB RAM**. Always use `en_core_web_sm`.
3. **NEVER** instantiate Presidio `AnalyzerEngine()` inside a request handler. Load it **once** at startup in FastAPI `lifespan`.
4. **NEVER** call Presidio/spaCy synchronously on FastAPI's async event loop. Always offload via `await asyncio.to_thread(...)`.
5. **NEVER** log raw, unredacted user prompts or raw PII in stdout, Supabase `audit_logs`, Langfuse, or exception stack traces.
6. **NEVER** fail-open on PII scanner errors or timeouts. If inspection fails, **block the request**.
7. **NEVER** check and update budgets in two separate non-atomic queries. Always use the atomic Postgres `reserve_budget` RPC + post-stream reconciliation.
8. **NEVER** power Next.js dashboard charts from Langfuse APIs (30-day window + 100 req/day Metrics API limit). Always query **Supabase**.
9. **NEVER** compress the user's core prompt or modify `<ENTITY_N>` redaction placeholders during compression.
10. **NEVER** run Promptfoo LLM-graded assertions (`llm-rubric`) against live Gemini Free in GitHub Actions CI—it will instantly hit `429` rate limits. Always use the local Mock LLM + deterministic assertions in CI.
11. **NEVER** rely on GitHub Actions cron jobs for Supabase keep-alive (GitHub disables scheduled workflows after 60 days of no commits). Always use **Vercel daily cron**.