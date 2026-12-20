# 08 — Testing Strategy & Cursor Playbook

> **Usage:** Upload this file when writing tests, CI/CD workflows, or asking ChatGPT/Gemini Pro to generate step-by-step instructions for Cursor.

## 1. AI Team Role Split
* **ChatGPT (Direct):** Primary Architect, step-by-step planner, debugger, and writer of Cursor implementation specs.
* **Gemini Pro (Direct):** Large multi-file / massive stack-trace debugger (1M token context window).
* **Perplexity (Claude Sonnet):** Quick, cited web lookups when Cursor uses outdated syntax for FastAPI, Presidio, Supabase, or Next.js.
* **Cursor:** Writes code, scaffolds files, runs `pytest` / `npm run build`, and commits to GitHub.

## 2. Strict Format for Architect → Cursor Prompts
Whenever the Architect gives instructions for Cursor, always output them in this exact structure:
1. **Goal:** 1–2 sentences on what this step achieves.
2. **Exact Files to Create / Edit:** Explicit file paths matching `06_ARCHITECTURE_AND_CONTRACTS.md`.
3. **Implementation Rules & Edge Cases:** Exact schemas, async/thread safety, and guardrails from `04` and `07`.
4. **Verification Commands:** Exact shell commands Cursor must run (`pytest backend/tests/...` or `npm run build`) before finishing.
5. **Commit Message:** Clean conventional commit message (e.g., `feat(pii): add sliding-window SSE buffer and fail-closed guard`).

## 3. $0 Testing & CI/CD Strategy
* **Mock LLM Provider (`USE_MOCK_LLM=true`):**
  * Deterministic streaming provider in FastAPI that echoes sanitized prompts and simulates `429` errors or long streams on demand.
  * Used for 100% of `pytest` unit tests and GitHub Actions CI runs (zero Gemini quota spent).
* **Required Pytest Coverage:**
  1. Streaming chunk-boundary PII split test (e.g., email split across 2 SSE chunks).
  2. Concurrent budget lock test (10 parallel requests against a small cap — assert zero overshoot).
  3. 500-error log hygiene test (assert raw fake SSN never appears in logs).
  4. Compression + placeholder preservation test (assert `<PERSON_1>` survives compression and rehydrates accurately).
  5. `429` failover test (assert `gemini-3.8-flash` 429 cleanly falls back to `gemini-flash-lite`).
* **Promptfoo Security Evals (`evals/promptfooconfig.yaml`):**
  * In GitHub Actions: boot FastAPI with `USE_MOCK_LLM=true`, wait for `GET /health` == `200`, run deterministic assertions (`contains`, `not-contains`, `is-json`) against fake SSNs, credit cards, and API keys.
  * Locally: run small-batch live Gemini red-team evals manually to capture benchmark numbers for the README.