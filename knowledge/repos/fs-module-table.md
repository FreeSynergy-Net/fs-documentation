---
type: Repo
title: "fs-module-table"
description: "Module table: records of person-defined kinds with typed fields; service slice T1-b is on main, store and packaging still open."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-table
tags: [table, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-table/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-table/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-table/blob/main/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-table/blob/main/catalog/commands.json
  - resource: https://github.com/FreeSynergy-Net/fs-module-table/tree/main
  - resource: https://github.com/FreeSynergy-Net/fs-module-table/tree/main/crates
generated: {by: "process:okf-seed-interim", at: "2026-12-14T20:48:31Z"}
---

# fs-module-table

## What it is

The module `table`: records of a kind a person defines (for example "Books" with a title text and a pages integer). It is the data side of the program `fs-data`. The README names the library crate `fs-table-module` (command keys, the kind description `RecordKind`, checked `FieldValue`s, the port `RecordPort` with a memory store). The CHECKLIST marks the service crate `fs-table-service` as done (`table.record.*` and `table.kind.*` commands, forms, texts en and de).

## Contents

- `.cargo/`
- `.config/`
- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `CHECKLIST.md`
- `Cargo.lock`
- `Cargo.toml`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `catalog/` (`commands.json`: seven commands, `table.record.list`, `.get`, `.add`, `.edit`, `.delete`, `table.kind.list`, `table.kind.get`)
- `clippy.toml`
- `crates/` (`fs-table-module`, `fs-table-service`)
- `texts/`

## Licence

MIT OR Apache-2.0, per `README.md` and `Cargo.toml` (`[workspace.package] license`). `LICENSE-APACHE` and `LICENSE-MIT` exist at the top level; there is no plain `LICENSE` file. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (`[workspace.package]` in `Cargo.toml`).
- Default branch: `unreviewed/t1-table-kind` per GitHub (`gh repo view`, read 2026-12-14). The files on this page are read from `main`, head 2ead5da (committed 2026-12-14T20:03:31Z).
- Last push: 2026-12-14T20:28:57Z (repository `pushedAt`).
- Progress: the README still says "slice T1-a"; the CHECKLIST marks T1-b (service, forms, texts, memory store behind `RecordPort`) as done on 2026-12-14. The release workflow and packaging are open.
- `Cargo.toml` has a development-only `[patch]` block that its own comment says must be removed before any release.

## Open items

Unchecked lines of `CHECKLIST.md` on `main`, verbatim (internal role names replaced by `[role]`):

- [ ] T1-a done in the crate: command keys, `RecordKind`, `FieldValue`, the port `RecordPort` and the memory store. Next: the store over the object model (fs-objects v5; TB-0 says whether run-time kinds fit), commands as handlers behind the door, the module contract (`ModuleRead` page/get/changes, `ModuleCore`) on the 0.7.0 names.
- [ ] Release workflow and packaging as a module (`metainfo.xml`, `.fs-rules.toml`, `catalog/types.bin`).
- [ ] `fs_kernel_types_records::Records` (find/get/shape/groups/changes + conformance suite): needs a query engine (filter, sort, group, search, per-person rights, locks, hidden fields) and a fixture for the suite's situations; not in T1-b. Next: decide between a generic adapter over the fs-records `MemoryRecords` double and the object store.
- [ ] Kinds are held in memory (`KindSet`, from the sample data): kind storage over the object model waits for the TB-0 decision.
- [ ] Handler objects instead of the `match` over the seven command keys in `apply` (as the document module's open card).
- [ ] Per-field refusal is the detail `field=code;...` of `invalid` (422) (`FieldFinding`); a typed wire field for it needs the contract.
- [ ] Kind names live in the namespace of their owner: the store (not this crate yet) prefixes or scopes the name by owner; N2 of the cut (a person's "Book" never merges with a later system kind).
- [ ] Kit rows: the module kit plus the `fs-records` conformance suite plus rows for the refusals (system kind name, `extends` only `Object`, `check_record` per field).
- [ ] Limits (fields per kind, records per page, text length) come from the settings profile of the module as data; none is in this crate.
- [ ] The dimension registry for `measure` columns: the store is given `BasicRules::with_dimensions` from data (UN-2); without it a measure field with a dimension is refused.
- [ ] T2 (later): `kind.create`, `kind.field.add`, `kind.field.rename`, `table.view.save`; the kind `Table` (extends `CreativeWork`).
- [ ] Records (`fs_kernel_types_records`) + its suite (tag gate G1).
- [ ] Additive typed issue list on `Refusal` (`Vec<RecordIssue>`) replaces `finding.rs` `field=code;` detail (tag gate G2; ask [role]).
- [ ] Switch `RecordPort` to the fs-objects v5 `fields` adapter when the [role] fs_field step lands (review note 3d: records are v5 objects rows, fs_field typed rows, WholeValue/PartValue, put with expect Revision).
- [ ] `table.refusal.<problem>` texts: the entries are in `texts/` from the ONE table `catalog/problems.toml`, checked by `tests/problems.rs` against the codes of `RecordProblem`/`TypeProblem`/`ValueProblem`; open: show them on the cell from the refusal (needs the typed issue list above).
- [ ] The `[patch]` block in the root `Cargo.toml` goes away when `fs-kernel-types` 0.1.12 is published.
