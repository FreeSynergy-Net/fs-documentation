---
type: Repo
title: "fs-module-table"
description: "Module table: tables with typed columns as AS2 objects; the repo is empty on origin."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-table
tags: [table, module, datatype]
sources: []
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:59:24Z"}
---

# fs-module-table

## What it is

Empty on origin: the repo has no branch and no default branch, so no files were read. Its GitHub description is "FreeSynergy module table: tables with typed columns as AS2 objects". Nothing else is stated on origin.

## Contents

Not stated (no files on origin).

## Licence

Not stated: no LICENSE file on origin; GitHub's `licenseInfo` is null.

## State

- Version: not stated.
- Default branch: none (no branches on origin).
- Branch `unreviewed/t1-table-kind`, head 9dedbd58 (not landed): first slice T1-a with the record kind, an async port `RecordPort` (names `OneField`, `RecordPage`) and an in-memory store.
- Last push: 2026-12-14T17:14:18Z.

## Findings of the first slice

- `check_record` and `check_value` take bare strings; they should take typed values (rule on primitives).
- Measure columns need a registry of dimensions in the basic rules.

## Open items

No checklist file on origin.
