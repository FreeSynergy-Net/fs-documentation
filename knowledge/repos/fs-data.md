---
type: Repo
title: "fs-data"
description: "Program data: tables of person-defined kinds over the module table, shown as one table window; description only, no code."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-data
tags: [data, program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-data/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-data/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-data/blob/main/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-data/tree/main/forms
  - resource: https://github.com/FreeSynergy-Net/fs-data/tree/main
generated: {by: "process:okf-seed-interim", at: "2026-12-14T20:48:31Z"}
---

# fs-data

## What it is

A data package: the program shows the records of a kind as a table, changes a value in a cell and adds a row. It holds no program code; the records are served by the module `table` (repo `fs-module-table`) and the editable cell is the component `table_edit` of `fs-components-fields`. The README says nothing here can be installed or run yet, and the design is in `DESIGN.md`. The blueprint `scaffold.toml` names the program `data`, the capability `tables`, the module `table`, one frontend (form `T-F1`, file `forms/T-F1-table.toml`).

## Contents

- `.fs-rules.toml`
- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `CHECKLIST.md`
- `CLAUDE.md`
- `DESIGN.md`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `catalog/`
- `conventions/`
- `forms/` (`T-F1-table.toml`)
- `scaffold.toml`
- `texts/`

## Licence

`LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. The README says "Dual licensed `MIT OR Apache-2.0`". GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (`[program] version` in `scaffold.toml`; no `Cargo.toml`).
- Default branch: `main`, head ac4d646.
- Last push: 2026-12-14T20:38:06Z (repository `pushedAt`).
- Slice T1 (per README and `scaffold.toml`): descriptions and texts only; not run against the host yet; not released (no tag).

## Open items

Unchecked lines of `CHECKLIST.md` on `main`, verbatim:

- [ ] Check T-F1 against the real block catalog (block `table-edit`, forms `rows@1.0.0` scope kind, `single-record@1.2.0`) and run `fs-starter --sample-data --picture` (owner: forms)
- [ ] Block `table-edit` (fs-components-fields `table_edit`, rev 677902b6, branch components-070-r5) registered in the block catalog; triggers `cell-edited` and `row-add-requested` mapped to `table.record.edit` / `record.add` (owner: components, forms)
- [ ] Host: a cell edit carries `expect` (revision) to `table.record.edit`; a stale revision is refused and shown on the cell (owner: contracts)
- [ ] Refusal sentences for the text keys `table.refusal.<problem>` have one owner (the module table texts, defined once); today no file holds them (owner: contracts)
- [ ] Single-record form `single-record@1.2.0` window for one record (needs `table.record.get`); not in T1-F1 yet
- [ ] Capability `tables` in fs-kernel-interfaces `schema/capabilities.txt`; then check the key in scaffold.toml (owner: contracts)
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once fs-module-table has its contract id and the CI pin is chosen
- [ ] The program opens as the command `fs-data`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Sample data: the module table ships "Books" (ten records); this program only points to it. Needs the module's branch merged
- [ ] T2 (later): kind editor form (`table.kind.create`, `table.kind.field.add`); measure column after UN-2 is tagged
