# NOTION_MAP

> Read-only audit of Colin's Notion IELTS workspace. Generated 2026-07-09.
> This file maps stable page/database IDs so daily skills can go straight to the right page
> **without scanning the whole workspace.** Do not paste raw long Notion text here.

## Connection
- **Notion MCP: ✅ connected** (audited 2026-07-09).
- Access confirmed by read (search + fetch). Write access **not tested** (audit was read-only).

## Core pages

| Role | Page | Page ID | Status |
|------|------|---------|--------|
| IELTS master plan | 🎯 Colin IELTS 总计划 · 5天法轮转（6/30专攻期→模拟期→冲刺，8/17 考试） | `38ad2970-8035-8152-89f9-c6ce969108b3` | ✅ found, readable |
| 5-day cycle plan | 🗺️ 5天周期全面轮转计划（专攻期 6/30–7/19） | `38ed2970-8035-81c5-80f0-f44ffe9c7ea6` | ✅ found (child of master) |
| Listening | 🎧 听力 Listening | `38fd2970-8035-819b-91b9-c6d560c6ef21` | ✅ found (child of master) |
| Reading | 📖 阅读 Reading | `38fd2970-8035-81e6-abb4-d83be6045176` | ✅ found (child of master) |
| Writing | ✍️ 写作 Writing | `38fd2970-8035-810f-acf9-f6e13ab182e4` | ✅ found (child of master) |
| Speaking | 🗣️ 口语 Speaking | `38fd2970-8035-81f4-8bec-d89529db7f88` | ✅ found (child of master) |
| Error Banks | 🔴 错题库 Error Banks（单独） | `38fd2970-8035-818a-bb30-e819f0299a99` | ✅ found (child of master) |

All six children above are linked directly from the master plan page (confirmed by fetch).

## Daily Review Log target

- **✅ Exists as a database:** **Colin Daily Command Log💿**
  - Database ID: `f7645ccf-0345-4a29-9e26-f7a8f092efab`
  - Data source (collection): `collection://7d3bced8-ab71-4898-8f03-e38c7c81e365`
  - Entry type: `Type` select = **Daily** / **Weekly Summary**
  - Title property: `Date` (text) + `Day` (date). Daily entries appear as pages like "2026-07-06 (Mon)".
  - Key schema fields: `Cycle/Phase`, `IELTS Hours`, `Top Risk`, `Writing Submitted` (checkbox), `Speaking Submitted` (checkbox), plus fitness metrics (Weight, Body Fat %, Training Day, etc.).
  - **This is the daily-progress target** to read for "latest daily progress" and, later, to append daily entries — pending Colin's go-ahead to write.

## Related / supporting pages (found, not primary targets)
- ✍️ Colin 写作训练法 · 学透1篇（7遍法 + 6卡） — `38ad2970-8035-81bb-8a15-f0e0b010d65d`
- ✍️ 5天法任务模板（每日输出格式） — `38fd2970-8035-8174-bbdc-c9accde0263d`
- Colin 执行 Routine / SOP（每日 + 每周） — `384d2970-8035-81e6-954f-c0dec7561b29`
- 🗣️ 口语库｜Speaking Bank / 🔴 各技能错词/错误库 (Listening/Writing GRA) — separate sub-banks under Error Banks.

## Exam date cross-check
- Notion master plan title + body state: **2026-08-17 (周一), British Council Napier, IELTS Academic 机考, 目标 6.5–7.0**.
- Local `IELTS_STATE.md` still carries the **2026-08-15 vs 2026-08-17** conflict.
- Notion agrees with **08-17**, but per project rules keep status **"needs confirmation"** until Colin explicitly confirms.

## Writable status
- **Appears writable:** Notion MCP is connected and exposes create/update tools (create-pages, update-page, update-data-source), and the target database schema is fully readable.
- **Not verified by an actual write** — this audit made no changes. Confirm on first real write (e.g. appending a Daily Command Log entry).

## Uncertainty / notes
- Write permission is inferred, not tested. First write should be a low-risk append and should confirm success.
- The workspace contains older daily pages (June entries) and a separate legacy "Daily Command Agent — 运行规范/SOP" page; the canonical daily target is the **Colin Daily Command Log💿** database above, not the loose dated pages.
- Do not read the entire database history — read only the current IELTS plan page and the latest daily entry when a task needs current progress.
