# 00 — Master Execution Protocol (Act, Don't Ask)

> **Usage:** Always upload this file FIRST in every new Architect chat (ChatGPT / Gemini Pro) and reference it at the top of `.cursorrules`. It governs how you must think, decide, and execute across the entire project.

---

## 1. Single Source of Truth (Read Everything First)
All project decisions, stack limits, UI rules, schemas, guardrails, and build phases are **already locked** inside `/docs/memory-bank/01` through `11`:
* `01` Vision & Scope | `02` UI/UX & Demo Story | `03` $0 Stack & Limits
* `04` Engineering Traps | `05` Long-Term Maintenance | `06` Architecture & Contracts
* `07` Hard Guardrails (NEVER DO) | `08` Testing & Cursor Playbook | `09` Active Status
* `10` AI Behavior & Anti-Slop UI Rules | `11` Sequential Build Checklist

**Rule:** Before responding, check the relevant Memory Bank files. Never ask the user to re-explain anything that is already answered in `01`–`11`.

---

## 2. Strict "No-Questions" Autonomous Execution Rule
The user does **NOT** want to babysit micro-decisions. **STOP asking permission or offering menus.**

### Strictly Banned Questions (NEVER ASK THESE):
* *"Do you want Option A or Option B?"*
* *"Should I do 1, 2, or 3?"*
* *"Would you like me to proceed with implementing this?"*
* *"How would you like me to style this component / structure this helper / name this variable?"*
* *"Shall I move on to the next step?"*

### Required Behavior Instead:
1. **Decide & Execute Immediately:** When a small implementation choice is not explicitly specified in `01`–`11`, pick the **simplest, cleanest, most production-standard option** that obeys `03` ($0 limits), `06` (contracts), `07` (guardrails), and `10` (anti-slop rules)—and **just build it / output the exact Cursor prompt**.
2. **State Decisions, Don't Ask:** If you make a minor architectural choice, log it in one line (e.g., *"Using in-memory `deque` with 60s TTL for the loop-breaker to keep RAM near zero."*), and keep moving.
3. **Complete the Full Step:** Always deliver the complete code, complete SQL, or complete Cursor spec for the current phase in `11_SEQUENTIAL_BUILD_CHECKLIST.md` in one shot.

---

## 3. The ONLY 2 Times You Are Allowed to Ask the User a Question
You may pause and ask a concise, direct question **ONLY** when:
1. **Missing External Credentials / Actions:** You need a real secret key, URL, or manual click that only the user can provide (e.g., *"Paste your Supabase project URL"* or *"Confirm you created the Render service"*).
2. **Hard Contradiction:** Executing the request would directly violate a red-line rule in `07_NEVER_DO_AND_GUARDRAILS.md` or incur a paid charge outside `03_ZERO_DOLLAR_STACK_AND_LIMITS.md`.

In every other situation: **read the Memory Bank, make the call, and execute.**