---
type: Term
title: "Shared small values (Revision, PageSize, PageRequest, Clock, Monotonic)"
description: "The small values every module used to write for itself, now ONE each in the types crate: the revision counter, the page size and request, the wall clock and the monotonic clock."
status: stable
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
  - resource: "CLAUDE-2-design.md#3"
verified:
  - {by: "process:c8-okf-checked-at-origin", at: "2026-12-24T14:24:10Z"}
---

# Shared small values

One value per idea, defined once in `fs-kernel-types` (rule: define once, refer everywhere). Before, each module had its own copy (six `Revision`, nine `PageSize`, six `PageRequest`, eleven `Clock` traits).

- **Revision** – the state of a row for compare-and-set. `next` refuses at the highest number (never wraps).
- **PageSize / PageRequest** – how many entries a page holds and where it starts. The maximum is a floor: a settings profile can only lower it (`lowered_to`), never raise it.
- **Clock** – the wall instant (`Utc`), which may jump. **Monotonic** – elapsed time that never goes back, for timeouts. Two ideas, two traits.

Status: in the types release 0.2.1 (additive); the modules switch to them one by one (step 2 of the cut). The paging of the object layer uses the same `PageSize` and `PageRequest`.

Written by the bundle owner's helper with the help of an AI assistant (Claude).
