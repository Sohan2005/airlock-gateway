# 05 — Long-Term Maintenance & Keep-Alive

> **Usage:** Upload this file when setting up health checks, cron jobs, cold-start UX, or database cleanup so the live portfolio stays online forever even after commits stop.

## 1. Zero-Commit Supabase Keep-Alive (Why We Don't Use GitHub Actions)
* **The Problem:** Supabase Free auto-pauses projects after 7 days of inactivity. GitHub Actions automatically **disables scheduled cron workflows after 60 days with no commits**—so a GitHub Actions keep-alive will silently die two months after you finish the project.
* **The Permanent $0 Solution (Vercel Daily Cron):**
  * Create a 1-row `health_check` table in Supabase with RLS allowing public read-only `SELECT` only.
  * Add a Next.js API route `/api/keep-alive` that executes a lightweight `SELECT id FROM health_check LIMIT 1`.
  * Schedule it once per day in `vercel.json` (`"schedule": "0 12 * * *"`).
  * Vercel Hobby supports up to 100 daily cron jobs per project and **never** disables them due to git inactivity.
* **Optional External Backup:** `cron-job.org` (free, no card) hitting Supabase's REST endpoint (`GET /rest/v1/health_check?select=id`) every 3–4 days.

## 2. Render Free Cold-Start Mitigation
* **The Problem:** Render Free sleeps after 15 minutes of inactivity and takes ~50–60 seconds to cold-start.
* **The Clean UX Fix:**
  * On Next.js landing page mount (`useEffect`), immediately fire a silent `GET ${NEXT_PUBLIC_GATEWAY_URL}/health` request in the background.
  * Display a clear status indicator in the header (`Waking up free-tier gateway...` → `Gateway Ready`) so recruiters never think the app is broken while reading the page.
  * Keep the `/health` endpoint ultra-lightweight (returns `200 OK` without calling Gemini or running Presidio).

## 3. Storage & Dashboard Longevity
* **500 MB Supabase Ceiling:** Automatically prune `audit_logs` and `folded_context` rows older than 30 days (or keep only the latest 5,000 rows) inside the daily `/api/keep-alive` maintenance job or a lightweight Postgres cleanup function.
* **30-Day Langfuse Window:** Because Langfuse Hobby only retains 30 days of trace visibility, **all** FinOps dashboard metrics (total spend, tokens saved, redactions) must be stored in and queried from **Supabase**, never Langfuse.