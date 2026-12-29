---
type: Repo
title: "fs-kernel-objects"
description: "The object store every program embeds: objects with a common shell, an activity log (undo, redo, change feed) and the command key behind each unit; packages fs-object-model and fs-objects; 0.5.0 on fs-types 0.2."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-kernel-objects
tags: [objects, store, undo, log, kernel]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-objects/blob/346de060/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-objects/blob/346de060/CHANGELOG.md
generated: {by: "process:okf-objects-050", at: "2026-12-22T04:50:00Z"}
---

# fs-kernel-objects

## What it is

The object store of the family (renamed from `fs-objects`; the packages keep their crate names `fs-object-model` and `fs-objects`). Programs keep objects, never SQL. Every change is a log entry written in the same step; the log gives undo and redo (per actor, persistent), the change feed and the retention rules. Objects marked sensitive are refused by an unencrypted store. The shell follows ActivityStreams 2; ids are time-ordered UUIDs.

## State

- 0.4.0 (21.12.2026): SQL schema 6 to 7, the column `activities.command`: the key of the command behind the head of a unit (`By::command`, `Activity.command`), so the object host can name it for a revert. `Activity` is `#[non_exhaustive]` (a struct literal in a consumer no longer builds). The migration is one-way.
- 0.5.0 (22.12.2026, tag v0.5.0 on 346de060, in the registry): the public dependency `fs-types` moves from 0.1 to 0.2 (`Reference::parse` normalises). Version-only diff; a consumer moves to fs-types 0.2 in the same go.
- The registry allow line was renamed to `FreeSynergy-Net/fs-kernel-objects` (fs-crates PR 84).

## Contents

- `crates/fs-object-model`: the shared shell and value types of an object.
- `crates/fs-objects`: the store (Turso), the log, undo and redo, the change feed, retention, the v5 migration scaffold.

## Open items

The list is `CHECKLIST.md` in the repo.
