# 04 — Engineering Traps & Fixes

> **Usage:** Upload this file when implementing core middleware, debugging subtle issues, or writing the "Hard Engineering Trade-Offs" section of the README.

## Part A: The 10 Subtle Gateway Traps

1. **Streaming Chunk-Boundary PII Leak:**
   * *Trap:* SSE chunks split sensitive strings (e.g., `"user@exa"` + `"mple.com"`), bypassing per-chunk scanners.
   * *Fix:* Maintain a bounded sliding lookbehind buffer across chunks until a safe delimiter is reached before emitting SSE frames.
2. **Concurrent Budget Race Conditions ("10-Request Overshoot"):**
   * *Trap:* Checking `spend < cap` then updating after the LLM returns lets concurrent requests blow past the budget.
   * *Fix:* **Atomic reserve-and-reconcile** via a Postgres RPC function (`UPDATE ... WHERE current_spend + reserve <= cap RETURNING ...`), then reconcile actual token cost post-stream.
3. **Missing Token Counts on Streams & Client Disconnects:**
   * *Trap:* Providers omit usage on streams unless requested, and early client disconnects cause unlogged "phantom spend."
   * *Fix:* Request stream usage metadata and run a local fallback tokenizer on streamed chunks inside a `finally` block if the client disconnects early.
4. **Presidio's Hardcoded Confidence Scores:**
   * *Trap:* spaCy NER does not output calibrated probabilities; Presidio assigns a fixed `~0.85` score, making threshold sliders useless.
   * *Fix:* Disable noisy default recognizers (like `DATE_TIME`), add custom regex + context-word recognizers (SSNs, API keys, credit cards), and add a tech allow-list (`FastAPI`, `Docker`, etc.).
5. **Context-Destroying Redaction:**
   * *Trap:* Replacing all names with `[PERSON]` breaks LLM entity coreference.
   * *Fix:* Use indexed, reversible placeholders (`<PERSON_1>`, `<PERSON_2>`) mapped in an ephemeral request-scoped vault, then rehydrate the streamed output.
6. **Leaking Raw PII Into Own Logs & Error Traces:**
   * *Trap:* Dumping raw request payloads into stdout, Langfuse, or 500 stack traces violates DLP even if the LLM never saw it.
   * *Fix:* Redact at the very first ingress boundary *before* logging, and write a Pytest test that forces a 500 error with a fake SSN to assert logs contain zero raw PII.
7. **Synchronous Guardrails & Audit Writes Wrecking Latency:**
   * *Trap:* Running CPU-bound Presidio directly inside `async def` freezes FastAPI's event loop; synchronous DB writes delay Time to First Token (TTFT).
   * *Fix:* Run Presidio in `await asyncio.to_thread(...)`, load `AnalyzerEngine()` **once** at startup in FastAPI `lifespan`, wrap calls in spaCy `nlp.memory_zone()`, and write Supabase/Langfuse audit logs asynchronously via `BackgroundTasks`.
8. **Semantic Cache Poisoning & Cross-Tenant Leaks:**
   * *Trap:* Caching rehydrated responses or unscoped keys leaks User A's data to User B.
   * *Fix:* Partition any cache key by `tenant_id` and `role`, and only cache sanitized, non-sensitive responses.
9. **"Hop 2" Leaks in Multi-Step Tool Calls:**
   * *Trap:* Scrubbing only the initial prompt misses PII/injections returned by downstream tools or RAG docs.
   * *Fix:* Apply per-hop inspection to every context/tool message in the payload array.
10. **Fail-Open Errors & Weak Identity:**
    * *Trap:* Letting requests pass if the scanner crashes, or using a single anonymous key for everything.
    * *Fix:* Always **fail-closed** (block on scanner error/timeout) and tag every request with `tenant_id` and `role`.

## Part B: The 4 Compression Middleware Traps (Caveman-Inspired)
1. **1,160-Token Rule Overhead Trap:** Full terse rulesets cost more input tokens than they save on short prompts. *Fix:* Use a compact ~150-token terse rule and display a live break-even calculation (`Net Tokens Saved = Output Saved - Rule Overhead`).
2. **Never Compress the User's Core Prompt:** Compressing the user's primary question degrades answer quality. *Fix:* Only fold/deduplicate *conversation history, repeated tool outputs, and retrieved RAG chunks*.
3. **Breaking Provider Prompt Caching:** Rewriting earlier turns on every request invalidates prefix caches. *Fix:* Preserve stable prefixes and only fold duplicate/aged blocks deterministically.
4. **Pipeline Ordering With PII Firewall:** PII redaction **must** run *before* compression, and the compressor must treat `<ENTITY_N>` placeholders as protected immutable tokens so rehydration never breaks.

## Part C: Langfuse & Render-Specific Traps
* **Langfuse Lost Traces on Spin-Down:** Always call `langfuse.flush()` in FastAPI's `lifespan` shutdown hook and at the end of background logging tasks so buffered traces aren't lost when Render sleeps.