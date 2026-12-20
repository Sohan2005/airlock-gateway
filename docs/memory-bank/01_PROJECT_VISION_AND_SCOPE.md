# 01 — Project Vision & Scope

> **Usage:** Upload this file to every new Architect chat so the AI never loses sight of what we are building and what is explicitly out of scope.

## 1. Project Identity
* **Official Product Name:** Airlock Gateway
* **Short Brand Name:** Airlock
* **Repository Name:** airlock-gateway
* **Official Category:** Enterprise AI Gateway (Governed AI Gateway / AI Control Plane)
* **Portfolio Title:** Airlock Gateway — Real-Time PII Firewall & AI FinOps Control Plane
* **GitHub Description:** An enterprise AI gateway that prevents sensitive data leakage, enforces atomic spending limits, and reduces LLM costs through intelligent routing and context compression.
* **Core Purpose:** A single, low-latency reverse proxy and live web dashboard that sits between users/agents and external LLMs to solve two enterprise blockers simultaneously:
  1. **Shadow-AI Data Loss Prevention (DLP):** Automatically detects, classifies, and redacts PII, credentials, and proprietary secrets *before* prompts leave the network—and safely rehydrates them in the response.
  2. **AI FinOps & Token Cost Governance:** Enforces real-time atomic token/dollar budgets, breaks runaway agent loops, routes simple prompts to cheaper/faster models, and compresses redundant context to cut token spend.

## 2. Core MVP Features (In Scope)
1. **Bidirectional PII/IP Firewall (4-Layer Inspection):**
   * Regex + checksums (credit cards/Luhn, SSNs/SINs, API keys like `sk-...`, phone numbers).
   * Lightweight NLP/NER via Microsoft Presidio + spaCy (`en_core_web_sm`).
   * Custom company deny-list (e.g., secret codenames like `"Project Titan"`) and tech allow-list (e.g., `"FastAPI"`, `"Docker"`).
   * 4-tier classification actions: `Public` (Allow), `Internal` (Allow + Log), `Confidential` (Redact with reversible `<PERSON_1>` placeholders + Rehydrate), `Restricted` (Block + Security Alert).
   * **Fail-Closed** behavior if the scanner errors or times out.
2. **Context & Output Compression Middleware (Caveman-Inspired):**
   * **Input Folding:** Detects duplicate tool outputs or repeated RAG/document chunks in multi-turn payloads and folds them into recoverable hash pointers (`[Folded: identical to turn 2, hash #a9f2]`).
   * **Opt-in Terse Mode:** Toggle (`Standard` vs. `Caveman / Terse Mode`) for dev/agent traffic using a compact ~150-token system rule (with Auto-Clarity override for security warnings) plus a live **Net $ / Tokens Saved** break-even meter.
3. **FinOps Budget Ledger & Loop-Breaker:**
   * Atomic reserve-and-reconcile budget enforcement in Supabase Postgres (prevents concurrent race-condition overshoots).
   * Loop-breaker that halts repeated identical/runaway prompts.
4. **2-Step Gemini Model Router + 429 Failover:**
   * Fast heuristics + semantic/intent routing between **Cheap/Fast Tier** (`gemini-flash-lite`) and **Complex/Smart Tier** (`gemini-3.8-flash`).
   * Asymmetric safety rule: default to the stronger model when confidence is ambiguous.
   * Automatic `429` rate-limit failover from `gemini-3.8-flash` down to `gemini-flash-lite`, logged visibly in the UI.
5. **100% Real, Zero-Simulation Live Web Demo:**
   * Recruiters paste their own text (with fake SSNs, credit cards, API keys, or bloated context) and watch real redaction, routing, compression, and budget caps execute live.

## 3. Explicit Non-Goals (Out of Scope)
* **No fake/simulated charts**—all metrics must come from real gateway requests stored in Supabase.
* **No paid cloud infrastructure** (no AWS, Azure, GCP billing, no credit cards on file).
* **No enterprise SSO / full OAuth2 identity provider**—use lightweight demo tenant/role selectors or simple scoped JWTs.
* **No separate Go proxy binary**—all compression logic stays lightweight inside FastAPI Python middleware.
* **No multi-vendor paid APIs** (no OpenAI, Anthropic, Groq, or OpenRouter).