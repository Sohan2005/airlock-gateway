# 09 — Active Status & Decision Log

> **Usage:** This is the ONLY living file. Update it at the end of every coding session (keep under 60 lines) and always upload it when starting a new Architect chat.

## 1. Current Phase
* **Status:** Phase 1 COMPLETE. Verification Gate 1 PASSED. Airlock Gateway is public at `https://github.com/Sohan2005/airlock-gateway` on `main`.
* **Next Immediate Task:** Phase 2, Task 2.1 — Create Supabase Free project without a credit card.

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
* Phase 2 implementation has not started.
* Production concurrent memory usage remains unverified.
* Phase 3 must replace the temporary Docker validation CMD.
* Phase 4 must resolve overlapping PII entity spans.

## 4. Architecture Decision Log (ADRs)
* **2026-12-20:** Locked combined **Airlock Gateway**, an Enterprise AI Gateway (PII Firewall + FinOps + lightweight Caveman-inspired compression). Dropped Groq and OpenRouter; standardized on **Google AI Studio (Gemini Free)** (`gemini-3.8-flash` + `gemini-flash-lite`) with `429` failover. Replaced GitHub Actions keep-alive with **Vercel daily cron** (`/api/keep-alive`). Standardized on `en_core_web_sm` + `asyncio.to_thread` + `lifespan` singleton for Render Free 512 MB RAM.
* **2026-12-20 — Git commit and verified bug-fix workflow**
  * **Solution:** After every verified task, passed Verification Gate, or user-confirmed bug fix, the Architect must explicitly ask "Do you want to commit this?" Only after approval, provide direct Cursor terminal commands using `git add` with exact file paths, `git commit -m`, and `git push`. Use only `feat(scope)`, `fix(scope)`, `test(scope)`, and `docs(scope)` Conventional Commit prefixes. Include related Memory Bank changes in the relevant commit or a separate `docs(memory-bank)` commit. Never bundle unrelated changes, stage everything indiscriminately, or commit broken code. Never use Cursor Agent solely to execute Git commands. Never commit or push automatically.
  * **Windows terminal lesson:** Use `git --no-pager` for Git inspection commands to avoid interactive `less` capturing pasted PowerShell commands. LF-to-CRLF warnings during the initial scaffold were verified as non-blocking.
* **2026-12-20 — Scaffold, identity and publication:** Task 1.1 initialized core rules, Memory Bank `00`–`11`, Airlock Gateway identity, and public repo `https://github.com/Sohan2005/airlock-gateway` (`main`, `origin/main`, commit `e9ec25172190feb0a4ae0c4d9ebd7aaf07adb76d`, 21 tracked files).
* **2026-12-20 — Phase 1 Task 1.2 backend dependencies**
  * **Solution:** Commit `e70864457e8c7a591c8df67cdb48793b9d168b53`. Python 3.13.5 64-bit. Venv: `%LOCALAPPDATA%\AirlockGateway\venvs\backend`. FastAPI 0.168.3, Pydantic 2.14.4, Presidio 2.2.366, spaCy 3.8.21 + `en_core_web_sm` 3.8.0. Supabase 2.34.3 requires `httpx<0.29`, retain httpx 0.28.1. Presidio requires `preshed<3.0.14`, resolved to 3.0.13. Langfuse 5.3.0 includes OpenTelemetry beta transitive dependencies.
  * **Why (Root Cause / Guardrail):** Preserve verified dependency compatibility, isolate Python packages outside OneDrive and protect Render Free resource constraints.
* **2026-12-20 — Phase 1 Task 1.3 / 1.3A Docker implementation**
  * **Solution:** Commit `d3d876cd1611f7110a932a6959f659296ea9efd8`. Base `python:3.13-slim-bookworm`. Multi-stage Docker build with flattened final scratch stage. Non-root runtime UID/GID 10001. Runtime venv `/opt/venv`. Exclude pytest and pytest-asyncio. Preserve httpx 0.28.1. Limit OpenBLAS, OMP and MKL threads to 1. Preserve NumPy OpenBLAS libraries from binary stripping. Preserve `/usr/share/doc` copyright notices. Set `TLDEXTRACT_PUBLIC_SUFFIX_LIST_URLS=""` and `TLDEXTRACT_CACHE=""` in the FINAL Docker stage. Use the bundled public suffix snapshot.
  * **Why (Root Cause / Guardrail):** Default tldextract behavior attempted public suffix downloads on first recognition. Explicit offline configuration prevents this dependency. Unconditional `/usr/share/doc` deletion removed package copyright notices and must not be reintroduced. Stripping vendored NumPy OpenBLAS libraries previously caused ELF loading failures. Recheck image size after future dependency additions.
* **2026-12-20 — Phase 1 Task 1.4 gitignore and environment templates**
  * **Solution:** Commit `b8c0708a060712c7704cc288d6792265e2317e5a`. Root, backend and frontend ignore rules protect secrets and local artifacts. Explicitly allow `backend/.env.example` and `frontend/.env.example`. Backend template has exactly eight variables. Frontend template has exactly four variables. `USE_MOCK_LLM=true`. `ALLOWED_ORIGINS=["http://localhost:3000"]`. `NEXT_PUBLIC_GATEWAY_URL=http://localhost:8000` is the only browser-exposed variable. Credential fields remain empty. `SUPABASE_SERVICE_ROLE_KEY` remains backend-only.
* **2026-12-20 — Phase 1 Verification Gate 1**
  * **Checklist Progress:** Phase 1 COMPLETE. Verification Gate 1 PASSED. Next unchecked task: Phase 2, Task 2.1 — Create Supabase Free project without a credit card.
  * **Files Modified:** `docs/memory-bank/09_ACTIVE_STATUS_AND_DECISIONS.md`; `docs/memory-bank/11_SEQUENTIAL_BUILD_CHECKLIST.md`
  * **Change / Issue:** Completed and verified the repository scaffold, persistent Cursor guardrails, Python dependency foundation, lightweight Docker image, offline NLP configuration and environment secret protection.
  * **Solution:** Verified Phase 1 implementation commits: `e9ec251` repository scaffold and project guardrails; `e708644` backend dependencies; `d3d876c` non-root Docker image and offline NLP support; `b8c0708` environment templates and secret protection. HEAD `b8c0708a060712c7704cc288d6792265e2317e5a` on `main` / `origin/main`. Four published commits. 29 tracked files.
  * **Verification:** Isolated venv `pip check`: No broken requirements found. All 13 direct pins matched. Docker image size 439,757,544 bytes (439.76 MB), linux/amd64, user 10001:10001. Offline email and credit-card recognition passed. DNS attempts: 0. Socket connection attempts: 0. Peak process RSS 160.25 MiB. 97 Debian copyright files preserved. No real `.env` files tracked. No tracked files accidentally ignored.
  * **Why (Root Cause / Guardrail):** Establish a verified, reproducible foundation before database integration and prevent future architecture drift.
  * **Current Blockers / Open Items:** Phase 2 implementation has not started. Production concurrent memory usage remains unverified. Phase 3 must replace the temporary Docker validation CMD. Phase 4 must resolve overlapping PII entity spans. Final documentation synchronization is not yet committed.
