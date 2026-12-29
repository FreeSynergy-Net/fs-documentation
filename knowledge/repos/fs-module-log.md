---
type: Repo
title: "fs-module-log"
description: "Planned module: errors and events stored as log entries in the database, with a seen mark and retention as settings; idea and checklist only, no code."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-log
tags: [module, log]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-log/blob/85466773/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-log/blob/85466773/CHECKLIST.md
generated: {by: "process:okf-repo-pages-2026-12-22", at: "2026-12-22T10:00:00Z"}
---

# fs-module-log

## What it is

A planned module that stores errors and events in the database as a log, so nobody copies error text by hand and sessions can read what went wrong. A log entry is a kind that extends Object: create, list, show, trash, restore and purge come from the shared object host. An entry holds a severity (a profile), the name of a text object, the module, the time and a context; secrets are never stored. An administrator marks an entry as seen (who and when). Two retention periods are settings: after how long a seen entry goes to the trash, and after how long more it is purged. Showing an error also writes it to the log, and every error offers a copy action (a workflow).

## State

Idea and plan only. The repository has a README and a first CHECKLIST on `main` (85466773), no code. It waits for the first step of the shared object layer.

## Open items

All lines of `CHECKLIST.md` are open; the first one waits for the object layer.
