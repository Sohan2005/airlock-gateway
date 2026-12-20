# 02 — UI, UX & Demo Story

> **Usage:** Upload this file when designing frontend components, dashboard copy, or demo presets in Next.js + Tailwind + Recharts.

## 1. Plain-English Pitch (For Non-Technical Audiences & UI Copy)
* **1-Sentence Pitch:** *"It's a smart security checkpoint and spending limit that sits between a company's employees and AI tools—so nobody accidentally leaks private company secrets or runs up a massive AI bill."*
* **Everyday Analogy:** **Airport Security + A Company Credit Card.**
  * **Security Guard (PII Firewall):** Automatically blacks out names, passwords, credit cards, and secrets into harmless fake labels before the AI sees them, then quietly puts the real details back when the answer returns.
  * **Spending Limit (FinOps Control):** Tracks every penny in real time, sends easy questions to cheaper AI models, saves smart models for hard questions, and hits the brakes if a team hits its budget or a program gets stuck in a loop.
* **UI Copy Rule:** Keep labels, tooltips, and status badges crystal-clear and jargon-free so both a non-technical recruiter and a Staff Engineer immediately understand what just happened.

## 2. Primary Page Layout (Split-Screen Live Playground)
1. **Top Status Bar:**
   * Live gateway health pill: `Gateway: Waking up free-tier container...` → `Gateway: Ready (Sub-50ms overhead)`.
   * Live Demo Budget Meter (e.g., `$0.012 / $0.050 Demo Cap` with a 1-click **Reset Demo Budget** button).
   * Toggles: `PII Firewall: ON`, `Terse Mode (Caveman): OFF/ON`, `Role: Engineering / Legal / Marketing`.
2. **Left Panel — Input & One-Click Demo Presets:**
   * Prompt input box + optional multi-turn/context paste area.
   * **5 One-Click Demo Buttons (Zero Friction for Visitors):**
     1. *Fake PII & Secret Leak* (contains synthetic name, fake SSN, fake credit card, and `sk-fake-...` key).
     2. *Simple Formatting Task* (triggers cheap `gemini-flash-lite` route).
     3. *Complex Debugging Task* (triggers strong `gemini-3.8-flash` route).
     4. *Bloated Context + Terse Mode* (demonstrates duplicate folding + output token savings).
     5. *Runaway Loop / Budget Cap* (triggers atomic budget block or loop-breaker).
3. **Center Panel — Live Gateway Inspector (The "X-Ray" View):**
   * **Redaction Diff:** Shows exact sanitized prompt sent to Gemini (`<PERSON_1>`, `<CREDIT_CARD_1>`) vs. raw input.
   * **Classification Badge:** `Public` / `Internal` / `Confidential (Redacted)` / `Restricted (Blocked)`.
   * **Routing & Failover Badge:** Model chosen, reason (`Rule` / `Semantic` / `429 Failover`), and proxy overhead in ms.
   * **Compression Meter:** Input tokens folded, output tokens saved, and **Net $ Saved** (after subtracting the ~150-token terse prompt overhead).
4. **Right Panel — Rehydrated AI Output:**
   * Streams the live response via SSE with placeholders cleanly rehydrated back to the user's original values.
5. **Bottom Section — Real-Time FinOps & Security Dashboard (Recharts):**
   * Powered strictly by **Supabase** (never Langfuse).
   * Charts: Cumulative Cost Saved (Routing + Compression), PII Entities Blocked/Redacted by Type, and Recent Audit Log Table (showing *redacted* previews only).