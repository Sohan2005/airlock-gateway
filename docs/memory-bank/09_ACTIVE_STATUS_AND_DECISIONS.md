# 09 — Active Status & Decision Log

> **Usage:** This is the ONLY living file. Update it at the end of every coding session (keep under 60 lines) and always upload it when starting a new Architect chat.

## 1. Current Phase
* **Status:** Phase 1 in progress. Task 1.1 completed and verified. Airlock Gateway scaffold and Memory Bank committed locally on `main`. Initial GitHub publication pending.
* **Next Immediate Task:** Phase 1, Task 1.2 — Backend dependencies and compatibility verification.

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
* Initial GitHub publication and remaining Phase 1 tasks.

## 4. Architecture Decision Log (ADRs)
* **2026-12-20:** Locked combined **Airlock Gateway**, an Enterprise AI Gateway (PII Firewall + FinOps + lightweight Caveman-inspired compression).
* **2026-12-20:** Dropped Groq and OpenRouter; standardized on **Google AI Studio (Gemini Free)** (`gemini-3.8-flash` + `gemini-flash-lite`) with `429` failover.
* **2026-12-20:** Replaced GitHub Actions keep-alive with **Vercel daily cron** (`/api/keep-alive`) to avoid GitHub's 60-day inactivity auto-disable.
* **2026-12-20:** Standardized on `en_core_web_sm` + `asyncio.to_thread` + `lifespan` singleton to fit safely inside Render Free's 512 MB RAM limit.
* **2026-12-20 — Git commit and verified bug-fix workflow**
  * **Checklist Progress:** Phase 1 Task 1.1 completed and verified. Next implementation task is Phase 1 Task 1.2.
  * **Files Modified:** `docs/memory-bank/09_ACTIVE_STATUS_AND_DECISIONS.md`
  * **Change / Issue:** Established mandatory Git commit and verified bug-fix workflow for a clean, recruiter-ready Git history.
  * **Solution:** After every verified task, passed Verification Gate, or user-confirmed bug fix, the Architect must explicitly ask "Do you want to commit this?" Only after approval, provide direct Cursor terminal commands using `git add` with exact file paths, `git commit -m`, and `git push`. Use only `feat(scope)`, `fix(scope)`, `test(scope)`, and `docs(scope)` Conventional Commit prefixes. Include related Memory Bank changes in the relevant commit or a separate `docs(memory-bank)` commit. Never bundle unrelated changes, stage everything indiscriminately, or commit broken code. Never use Cursor Agent solely to execute Git commands. Never commit or push automatically.
  * **Why (Root Cause / Guardrail):** Maintain an incremental, auditable, recruiter-ready Git history with isolated features, verified fixes, and explicit user approval.
  * **Current Blockers / Open Items:** Initial GitHub publication and remaining Phase 1 tasks.
* **2026-12-20 — Phase 1 Task 1.1 monorepo scaffold and guardrails**
  * **Checklist Progress:** Phase 1 Task 1.1 completed and verified. Repository scaffold and Memory Bank committed locally on `main`. Next implementation task is Phase 1 Task 1.2. Phase 1 remains in progress.
  * **Files Modified:** `.cursor/rules/core.mdc`; `.cursorrules`; `backend/app/middleware/.gitkeep`; `backend/app/providers/.gitkeep`; `backend/app/services/.gitkeep`; `backend/tests/.gitkeep`; `frontend/app/api/keep-alive/.gitkeep`; `frontend/components/.gitkeep`; `evals/.gitkeep`; `docs/memory-bank/00_MASTER_EXECUTION_PROTOCOL.md`; `docs/memory-bank/01_PROJECT_VISION_AND_SCOPE.md`; `docs/memory-bank/02_UI_UX_AND_DEMO_STORY.md`; `docs/memory-bank/03_ZERO_DOLLAR_STACK_AND_LIMITS.md`; `docs/memory-bank/04_ENGINEERING_TRAPS_AND_FIXES.md`; `docs/memory-bank/05_LONG_TERM_MAINTENANCE_AND_KEEP_ALIVE.md`; `docs/memory-bank/06_ARCHITECTURE_AND_CONTRACTS.md`; `docs/memory-bank/07_NEVER_DO_AND_GUARDRAILS.md`; `docs/memory-bank/08_TESTING_STRATEGY_AND_CURSOR_PLAYBOOK.md`; `docs/memory-bank/09_ACTIVE_STATUS_AND_DECISIONS.md`; `docs/memory-bank/10_AI_BEHAVIOR_AND_UI_DESIGN_RULES.md`; `docs/memory-bank/11_SEQUENTIAL_BUILD_CHECKLIST.md`
  * **Change / Issue:** Initialized the monorepo scaffold and persistent Cursor project guardrails. Normalized all 12 Memory Bank filenames.
  * **Solution:** Use `.cursor/rules/core.mdc` with `alwaysApply: true` as the primary Cursor rule and root `.cursorrules` as a minimal compatibility reference. Preserve the locked architecture from document 06.
  * **Why (Root Cause / Guardrail):** Prevent architecture drift, context loss, accidental paid dependencies, premature implementation, and inconsistent AI-generated code across development sessions.
  * **Current Blockers / Open Items:** Initial GitHub publication and remaining Phase 1 tasks.
* **2026-12-20 — Airlock Gateway project identity**
  * **Checklist Progress:** Phase 1 Task 1.1 completed and verified. Next implementation task is Phase 1 Task 1.2 — Backend dependencies and compatibility verification.
  * **Files Modified:** `.cursor/rules/core.mdc`; `.cursorrules`; `docs/memory-bank/01_PROJECT_VISION_AND_SCOPE.md`; `docs/memory-bank/06_ARCHITECTURE_AND_CONTRACTS.md`; `docs/memory-bank/09_ACTIVE_STATUS_AND_DECISIONS.md`; `docs/memory-bank/10_AI_BEHAVIOR_AND_UI_DESIGN_RULES.md`
  * **Change / Issue:** Established Airlock Gateway as the official product identity and standardized repository naming.
  * **Solution:** Use Airlock Gateway as the product name, Airlock as the short brand name, airlock-gateway as the canonical repository name, and Enterprise AI Gateway as the product category.
  * **Why (Root Cause / Guardrail):** Maintain consistent product identity across architecture documentation, Cursor rules, GitHub, frontend development, deployment and portfolio materials.
  * **Current Blockers / Open Items:** Initial GitHub publication and remaining Phase 1 tasks.
