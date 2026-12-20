---
name: task-log-manage
description: Use when starting, finishing or looking up a task in this repo. Explains docs/tasks and docs/log, how to add a task, close it with a log, and archive old entries.
---

# Task and log management

## Layout

```text
docs/tasks/index.md              table: ID, title, status, priority, link
docs/tasks/T-XXX-slug.md         one task: goal, context, steps, acceptance, files
docs/tasks/archive/              old done tasks (only when over 20 done)
docs/log/index.md                table of finished work ("do not read" header)
docs/log/YYYY-MM-DD-slug.md      one log: what, files, result, open issues
docs/log/archive/                old logs (only when over 20)
```

## Start a task

1. Read `docs/tasks/index.md` only. Open the one task file you need.
2. Set its status to `doing` in the index and the file.
3. New work with no task: add the next `T-XXX` row and file first.

## Finish a task

1. Set status to `done` in the index and the task file.
2. Write `docs/log/YYYY-MM-DD-slug.md` with the "do not read" header line, then: What was done, Files changed, Result (what was tested and how), Open issues.
3. Add one row to `docs/log/index.md` (summary under ~100 characters).
4. Do not copy docs into the log; link them.

## Archive

When more than 20 entries are done, move the oldest to the `archive/` folder and link `archive/index.md` from the main index.

## Do not

- Read the whole `docs/log/` folder. Use the index.
- Remove the "do not read" header from log files.
