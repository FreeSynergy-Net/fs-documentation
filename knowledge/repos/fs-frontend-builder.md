---
type: Repo
title: "fs-frontend-builder"
description: "Program to build your own frontends from modules and blocks; data only, no code, nothing built yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-frontend-builder
tags: [program, frontend, forms]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-frontend-builder/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-frontend-builder/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-frontend-builder/blob/main/scaffold.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:11:03Z"}
---

# fs-frontend-builder

## What it is

A program for building your own frontends: pick modules and their forms, choose the blocks that fit, wire them together, check, preview with sample data, save as your own frontend, and export or share it. Per the README it has no code of its own, only Forms, a manifest, texts, icon names and sample data, and a frontend it builds is data that runs no code.

## Contents

- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHECKLIST.md`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `SECURITY.md`
- `scaffold.toml`

## Licence

MIT OR Apache-2.0 is not stated in the README; the README names no licence. Both `LICENSE-APACHE` and `LICENSE-MIT` exist at the top level and there is no plain `LICENSE` file. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 in `scaffold.toml` (blueprint of a data-only program; the README says nothing is built).
- Default branch: `main`.
- Last push: 2026-12-14 (GitHub `pushedAt`: 2026-12-14T10:43:01Z).

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] FB-5: program as data only: windows for the module list (installed and loadable, with the forms each delivers), the block palette (filtered by the compatibility check), the canvas (drop zones, dock and float), the wiring form, the check list, the preview, save and save-as, export. Waits for FB-2 (component swap), FB-3 (layouts contract) and LP-3.
- [ ] The label, icon and danger class of a bound command come from the command's own text and icon objects: a frontend can place a command but never rename it.
- [ ] Import shows every writing or destructive command the frontend binds and asks the person to accept that list once, in person, before first use (signed or unsigned alike); a later revision that adds such a binding asks again.
- [ ] Preview (FB-4, seat in the starter): the preview window shows sample data by default and never writes a record, sends anything or runs a workflow; a frontend built for others is previewed with sample data, not with other people's records.
- [ ] FB-6: export and import forms (TOML, the chain of `extends` resolved to names and versions, required modules and blocks with version ranges, licence object chosen by the author, default CC BY 4.0 as data).
- [ ] FB-7: AI-built drafts: an AI change is a new draft revision that the person accepts again in person; the AI never writes the accepted revision.
- [ ] Sample data: two small module sets with fixed records, no network.
- [ ] Release caller (package build) once FB-5 has content.
