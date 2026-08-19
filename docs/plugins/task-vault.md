---
layout: plugin.liquid
dir: task-vault
title: Task Vault
desc: One file per task with UUID identity, a seven-state machine, an append-only execution log, delegation to AI coding agents, and hooks.
version: 0.2.0
pluginIds: ["task-vault"]
---
## Task Vault

A structured task manager for Obsidian: **one file per task**, stable UUID identity, a
seven-state machine, an append-only execution log, and first-class delegation to AI
coding agents — without giving up plain-Markdown portability.

> Every task is still a normal note. Frontmatter carries the structure (`id` / `status` /
> `due` / `priority` / `project` …); the body holds the task description and the
> execution log. Your data outlives the plugin.

### Why

Checklist plugins make a task a fragile line of text: edit one word and its identity
changes, sync layers break, and there is nowhere to record *why* a decision was made.
Task Vault fixes the data model first:

- **UUID identity** — title, dates and tags are freely editable; the task keeps its identity.
- **Seven-state machine** — inbox → todo → doing → waiting / blocked (derived) → done / cancelled, with legal-transition-only UI.
- **Execution log** — append-only, typed entries (decision / comment / blocker) plus state-migration records; the task file *is* the record.
- **AI-agent delegation** — pick an agent, write the instruction into the task file, fire your own dispatch hook; one click copies a ready-to-execute brief.
- **Sidebar cockpit** — capture bar (`!high @project #tag 明天3点`), Today / Overdue / This week / Done-today buckets, countdown badges, per-project folding.

### Features

- Sidebar cockpit with natural-language capture (Chinese & English date phrases)
- Checkbox complete that walks the legal chain to done in one gesture
- Reschedule via the date chip (date & datetime granularity)
- Right-click detail popover: status menu, quick-fill log entry, delegation
- `记一条执行记录` command (default `Cmd+Shift+L`) — log an entry against the task file open in the editor
- Terminal-state hook and dispatch hook (plain shell commands you configure)
- Optional Apple Reminders mirror (Python scripts, `scripts/reminders_sync.py`)

### Data model

```yaml
---
id: <UUID>          # identity, never changes
title: Fix neutralizeFence regex tolerance
status: doing       # inbox|todo|doing|waiting|blocked|done|cancelled
due: 2026-08-20T22:00
priority: high
project: "[[work]]"
---
## 任务描述
…
## 执行记录
- 2026-08-20 09:40 · **todo→doing** · `user`
  Picking up: …
```

### Limitations

- Desktop only (local hooks + file APIs).
- UI strings and the two body-section headings are Chinese; localization is planned.

### Links

- [Author — 官小西 (guancyxx)](https://guancyxx.cn) · [GitHub](https://github.com/guancyxx)
- [Repository & docs](https://github.com/guancyxx/task-vault)
- Full protocol spec (Chinese): [`docs/任务系统规范.md`](https://github.com/guancyxx/task-vault/blob/main/docs/%E4%BB%BB%E5%8A%A1%E7%B3%BB%E7%BB%9F%E8%A7%84%E8%8C%83.md)
