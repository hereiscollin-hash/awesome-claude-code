---
name: close-day
description: End-of-day closure for Colin's IELTS routine. Records what was completed/unfinished into DAILY_LOG.md and sets tomorrow's first priority in IELTS_STATE.md. Use at the end of the day to wrap up and hand off to tomorrow.
---

# close-day

Wrap up Colin's day and prepare tomorrow's starting point. Default output language: Chinese.

## Steps

1. **Confirm completion.** If it is unclear what Colin actually finished today, **ask him** what was completed and what was left unfinished before writing anything. Do not assume.
2. **Append to `progress/DAILY_LOG.md`** (newest entry on top): today's date, completed tasks, and unfinished tasks. Keep entries short — a few bullets, no raw dumps.
3. **Update `progress/IELTS_STATE.md`:**
   - Refresh `Last updated`.
   - Carry unfinished items into `Today's unresolved task`.
   - Set **`Tomorrow's first priority`**.
   - Update phase / weaknesses only if they genuinely changed.
   - **Keep the file under 800 words.** Trim old detail rather than growing it.
4. Optionally note whether the email summary draft should be refreshed — but do **not** send anything.

## Do NOT
- Do **not** preserve raw long Notion or PDF text in either file — summarize to the essentials only.
- Do **not** reread full PDFs unless Colin explicitly asks.
- Do **not** send email automatically.
- Do **not** rely on old chat history — use the state file and the log.
