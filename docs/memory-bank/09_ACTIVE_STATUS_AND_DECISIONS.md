# 09 — Active Status & Decision Log

> **Usage:** This is the ONLY living file. Update it at the end of every coding session (keep under 60 lines) and always upload it when starting a new Architect chat.

## 1. Current Phase
* **Status:** Phase 1 in progress. Task 1.1 published. Task 1.2 completed and verified locally. Airlock Gateway is public at `https://github.com/Sohan2005/airlock-gateway` on `main`.
* **Next Immediate Task:** Phase 1, Task 1.3 — Dockerfile and image size verification.

## 2. Milestone Checklist
- [x] Repo scaffold + `.cursorrules` + `00`–`11` Memory Bank committed
- [ ] Supabase project created + SQL schema (`health_check`, `tenant_budgets`, `audit_logs`, `reserve_budget` RPC)
- [ ] FastAPI core + `lifespan` Presidio loader + Mock LLM + `/health`
- [ ] PII Firewall (4-layer + reversible `<ENTITY_N>` vault + fail-closed + streaming buffer)
- [ ] Context Compression Middleware (duplicate folding + compact Terse Mode)
- [ ] Atomic Budget Lock + Loop-Breaker + 2-Step Gemini Router (`429` failover)
- [ ] Pytest suite + GitHub Actions CI + Promptfoo deterministic evals
- [ ] Next.js Split-Screen Playground + 5 Demo Presets + Recharts FinOps Dashboard
- [ ] Deployed live on Render (Free) + Vercel (Hobby) + Daily `/api/keep-alive` cron verified

## 3. Known Bugs / Open Blockers
* Task 1.2 commit pending.
* Docker image size below 450 MB remains unverified.
* Runtime memory below 512 MB remains unverified.

## 4. Architecture Decision Log (ADRs)
* **2026-12-20:** Locked combined **Airlock Gateway**, an Enterprise AI Gateway (PII Firewall + FinOps + lightweight Caveman-inspired compression).
* **2026-12-20:** Dropped Groq and OpenRouter; standardized on **Google AI Studio (Gemini Free)** (`gemini-3.8-flash` + `gemini-flash-lite`) with `429` failover.
* **2026-12-20:** Replaced GitHub Actions keep-alive with **Vercel daily cron** (`/api/keep-alive`) to avoid GitHub's 60-day inactivity auto-disable.
* **2026-12-20:** Standardized on `en_core_web_sm` + `asyncio.to_thread` + `lifespan` singleton to fit safely inside Render Free's 512 MB RAM limit.
* **2026-12-20 — Git commit and verified bug-fix workflow**
  * **Solution:** After every verified task, passed Verification Gate, or user-confirmed bug fix, the Architect must explicitly ask "Do you want to commit this?" Only after approval, provide direct Cursor terminal commands using `git add` with exact file paths, `git commit -m`, and `git push`. Use only `feat(scope)`, `fix(scope)`, `test(scope)`, and `docs(scope)` Conventional Commit prefixes. Include related Memory Bank changes in the relevant commit or a separate `docs(memory-bank)` commit. Never bundle unrelated changes, stage everything indiscriminately, or commit broken code. Never use Cursor Agent solely to execute Git commands. Never commit or push automatically.
  * **Windows terminal lesson:** Use `git --no-pager` for Git inspection commands to avoid interactive `less` capturing pasted PowerShell commands. LF-to-CRLF warnings during the initial scaffold were verified as non-blocking.
* **2026-12-20 — Scaffold, identity and publication:** Task 1.1 initialized core rules, Memory Bank `00`–`11`, Airlock Gateway identity, and public repo `https://github.com/Sohan2005/airlock-gateway` (`main`, `origin/main`, commit `e9ec25172190feb0a4ae0c4d9ebd7aaf07adb76d`, 21 tracked files).
* **2026-12-20 — Phase 1 Task 1.2 backend dependencies**
  * **Checklist Progress:** Phase 1 Task 1.2 completed and verified locally. Next implementation task: Phase 1 Task 1.3 — Dockerfile and image size verification. Phase 1 remains incomplete.
  * **Files Modified:** `backend/requirements.txt`; `docs/memory-bank/09_ACTIVE_STATUS_AND_DECISIONS.md`
  * **Change / Issue:** Established and verified all 13 direct backend dependencies in two isolated Python environments.
  * **Solution:** Python 3.13.5 64-bit. Venv: `%LOCALAPPDATA%\AirlockGateway\venvs\backend`. Source: `backend/requirements.txt`. FastAPI 0.168.3, Pydantic 2.14.4, Presidio 2.2.366, spaCy 3.8.21 + `en_core_web_sm` 3.8.0. Supabase 2.34.3 requires `httpx<0.29`, retain httpx 0.28.1. Presidio requires `preshed<3.0.14`, resolved to 3.0.13. Langfuse 5.3.0 includes OpenTelemetry beta transitive dependencies.
  * **Verification:** Both environments passed `pip check`. Imports, Pydantic v2, spaCy `memory_zone`, Presidio `EMAIL_ADDRESS` detection and FastAPI TestClient checks passed. No forbidden heavyweight NLP dependencies were installed.
  * **Why (Root Cause / Guardrail):** Preserve verified dependency compatibility, isolate Python packages outside OneDrive and protect Render Free resource constraints.
  * **Current Blockers / Open Items:** Task 1.2 commit pending. Docker image size below 450 MB remains unverified. Runtime memory below 512 MB remains unverified.
