---
type: Repo
title: "fs-writers"
description: "Program writers: a data package for text documents in CommonMark; descriptions and sample data only, no program code."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-writers
tags: [document, program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-writers/blob/de02980e/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-writers/blob/de02980e/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-writers/blob/de02980e/CHECKLIST.md
generated: {by: "process:okf-round13", at: "2026-12-16T16:18:47Z"}
---

# fs-writers

## What it is

A data package: it holds no program code. Per its README it describes the program that lists text documents (CommonMark) and edits one in an editor, with the forms `D-F1` (list) and `D-F2` (one document). Documents are to be served by the module `document` (`fs-module-document`, see [its page](fs-module-document.md)) and the author comes from the module `person`. It is descriptions and sample data only, not released (no tag).

## Contents

On `main` (head de02980e):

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

- Version 0.0.1, not tagged. `main` is de02980e: release caller with the Windows MSI, generated `windows` check job, tool pin d987828f.
- With fs-starter 0.9.0 and sample data the list opens (column headers show raw field names); the editor does not show its document (the block `code-editor` cannot draw the AI mark). The tag waits for both and for fs-module-document in the channel.

## Open items

The list is `CHECKLIST.md` on `main` (de02980e); not copied here.
