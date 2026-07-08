---
name: daily-checkin
description: Build Colin's ranked IELTS plan for today and refresh the email-style summary draft. Reads IELTS_STATE.md first and the last few DAILY_LOG entries; touches Notion/Gmail only when scoped and needed. Use for the daily morning/start-of-day check-in.
---

# daily-checkin

Produce today's ranked IELTS plan for Colin and update the email summary draft. Default output language: Chinese.

## Steps

1. **Read `progress/IELTS_STATE.md` first.** This is always the starting point — current phase, weaknesses, unresolved task, tomorrow's first priority.
2. **Read `progress/DAILY_LOG.md` — last 1–3 entries only.** Never read the whole log.
3. **Notion (only if the task needs current progress):** if Notion tools are available, read **only** today's / the last-updated IELTS plan page and the latest daily progress page. Do **not** traverse Notion history.
4. **Gmail (only if available):** search **only** for urgent IELTS / admission / British Council / exam-related notices. Do **not** scan the general inbox.
5. **Generate today's ranked plan** using the default output format from `CLAUDE.md`:
   1. 当前状态
   2. 今日优先级
   3. 精确任务清单
   4. 今天不要做什么
   5. 晚上收尾标准
   6. 邮件 / Notion 更新摘要 (if needed)
   Keep it actionable and ranked. No long historical review.
6. **Update `progress/EMAIL_SUMMARY_DRAFT.md`** using `templates/email_summary_template.md`. This is a **draft only** — never send. Only create/update the draft unless Colin explicitly says "send".

## Do NOT
- Do **not** update `progress/IELTS_STATE.md` unless Colin asks, or the plan itself includes end-of-day closure (that is `/close-day`'s job).
- Do **not** reread full PDFs (e.g. the `C17 Test2 Listening Review` PDF) unless Colin explicitly asks.
- Do **not** rely on old chat history.
- Do **not** send any email.
- If the exam date comes up, present it as **needs confirmation** (2026-08-15 vs 2026-08-17 British Council Napier).
