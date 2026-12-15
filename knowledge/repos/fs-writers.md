---
type: Repo
title: "fs-writers"
description: "Program writers: a data package for text documents in CommonMark; descriptions and sample data only, no program code."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-writers
tags: [document, program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-writers/blob/81c1b204/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-writers/blob/81c1b204/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-writers/blob/81c1b204/CHECKLIST.md
generated: {by: "process:okf-round8", at: "2026-12-15T12:00:00Z"}
---

# fs-writers

## What it is

A data package: it holds no program code. Per its README it describes the program that lists text documents (CommonMark) and edits one in an editor, with the forms `D-F1` (list) and `D-F2` (one document). Documents are to be served by the module `document` (`fs-module-document`, see [its page](fs-module-document.md)) and the author comes from the module `person`. Slice D0 is descriptions and sample data only, not run against the host yet, not released (no tag).

## Contents

On `main` (head 81c1b204):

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

- Version: 0.0.1 (`program.version` in `scaffold.toml`, blueprint schema 2), not tagged. The changelog heading says 0.0.1 for slice D0.
- Description only, no program code. The forms were checked on paper against the block catalog (fs-components 1aae9bea) and `fs-kernel-forms` 0a5eb44 (the trigger `save` became the page trigger `submit`, `document.trash` dropped because the module serves no delete); `fs-starter --sample-data --picture` has NOT been run, the host is not released. The `[contract]` block is in `scaffold.toml`.
- Default branch: `unreviewed/d0-description` (GitHub). `main` exists and is the head named here. Setting the default branch to `main` is a step for the user or the strategy, not done.
- Last push: 2026-12-15T11:06:36Z.

## Open items

Unchecked lines of `CHECKLIST.md` at 81c1b204; the host cards are still open:

- [ ] Run `fs-starter --sample-data --picture` on both descriptions once a host with the layout check is released
- [ ] Card for the block contract of fs-components: block `code-editor` has `accepts = []`, so it has no command slot; Save is a page trigger (`submit`)
- [ ] Card for the catalog of fs-tool-release: the key `document` is missing, so the blueprint check says `capability-unknown`
- [ ] Add the `[ci]` block of scaffold.toml once the CI pin of the release caller is decided
- [ ] Host: command with input from a form action (H1) and row opens the editor (H2): if missing, show list and editor in two windows
- [ ] Reading view with formatted text and clickable links needs form `document@1` (H5)
- [ ] Capability `document` in the host (H6): confirm the host pins the interfaces line that lists it
- [ ] Delete of a document: no command in `fs-module-document` yet (see [fs-module-document](fs-module-document.md))
- [ ] Windows: release caller keeps `windows-targets` empty (data package, no binary); confirm that the rule "Windows always on" is met by the module service
