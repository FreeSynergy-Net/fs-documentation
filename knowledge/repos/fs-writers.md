---
type: Repo
title: "fs-writers"
description: "Program writers: a data package for text documents in CommonMark; descriptions and sample data only, no program code."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-writers
tags: [document, program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-writers/blob/unreviewed/d0-description/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-writers/blob/unreviewed/d0-description/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-writers/blob/unreviewed/d0-description/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:59:24Z"}
---

# fs-writers

## What it is

A data package: it holds no program code. Per its README it describes the program that lists text documents (CommonMark) and edits one in an editor, with the forms `D-F1` (list) and `D-F2` (one document). Documents are to be served by the module `document` (`fs-module-document`, empty on origin) and the author comes from the module `person`. Slice D0 is descriptions and sample data only, not run against the host yet, not released (no tag).

## Contents

On the default branch `unreviewed/d0-description`:

- `.fs-rules.toml`
- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `CHECKLIST.md`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `catalog/`
- `forms/`
- `scaffold.toml`

## Licence

`LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. The README states "Dual licensed MIT OR Apache-2.0". GitHub's detector reports Apache-2.0 only.

## State

- Version: 0.0.1 (`program.version` in `scaffold.toml`, blueprint schema 2).
- Default branch: `unreviewed/d0-description` (as GitHub reports it; other branches not checked).
- Last push: 2026-12-14T17:23:31Z.

## Open items

From `CHECKLIST.md` on the default branch, unchecked lines verbatim:

- [ ] Check D-F1/D-F2 against the real block catalog (grid, code-editor, single-record@1.1.0, rows@1.0.0) and run `fs-starter --sample-data --picture`
- [ ] Capability `documents` in fs-kernel-interfaces `schema/capabilities.txt` (card H6); then check the key in scaffold.toml
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once fs-module-document has its contract id and the CI pin is chosen
- [ ] Host: command with input from a form action (H1) and row opens the editor (H2): if missing, show list and editor in two windows
- [ ] Reading view with formatted text and clickable links needs form `document@1` (H5)
- [ ] Windows: release caller keeps `windows-targets` empty as in fs-calendars (data package, no binary); confirm with [controller] that the rule "Windows always on" is met by the module service
