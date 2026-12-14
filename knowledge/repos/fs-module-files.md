---
type: Repo
title: "fs-module-files"
description: "Module files: folders, rename, trash and restore through a storage provider; code only on a branch, not on the default branch."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-files
tags: [files, module]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-files/blob/unreviewed/first-slice/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-files/blob/unreviewed/first-slice/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-files/blob/unreviewed/first-slice/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:59:24Z"}
---

# fs-module-files

## What it is

On the default branch `main` the repo holds only a `LICENSE` file, so the code is empty on origin there. The code is on the branch `unreviewed/first-slice` (a working version, lightly tested, not released): the service serves the entries of a local folder to the forms host as the form `rows@1.0.0` and takes commands to list, look up, create folders, rename, move, trash, restore and delete entries. Per the branch README it needs the module `person` for the owner.

## Contents

On `main`:

- `LICENSE`

On branch `unreviewed/first-slice`, top level:

- `.cargo/`
- `.fs-rules.toml`
- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `CHECKLIST.md`
- `Cargo.lock`
- `Cargo.toml`
- `DESIGN.md`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `catalog/`
- `clippy.toml`
- `crates/`
- `metainfo.xml`
- `texts/`

## Licence

On `main`: one file `LICENSE`, whose text was not read; GitHub's detector reports Apache-2.0 (`licenseInfo`).

On branch `unreviewed/first-slice`: `LICENSE-APACHE` and `LICENSE-MIT` exist; the README and `Cargo.toml` (`license = "MIT OR Apache-2.0"`) state the dual licence MIT OR Apache-2.0.

## State

- Version: 0.0.1 (`Cargo.toml` on the branch; "first slice, not released").
- Default branch: `main`.
- Last push: 2026-12-14T16:25:34Z.

## Open items

No checklist on `main`. From the branch `unreviewed/first-slice`, `CHECKLIST.md`, unchecked lines verbatim:

- [ ] `fs-storage` is `publish = false` (branch `next/0.7.0` of fs-kernel-interfaces): release it, then drop the `[patch.freesynergy]` line and use the registry version.
- [ ] `fs-lib-storage-local` is not released (branch `unreviewed/first-slice`): release it, then drop the second `[patch.freesynergy]` line.
- [ ] The capability keys `files.*` are on the branch `unreviewed/capabilities-files-keys` of fs-kernel-interfaces: wait for the release that carries them (the starter drops a command with an unknown key), then raise `fs-interfaces`.
- [ ] Entry of the repo in the release tooling (the preapproved list, the module and repo rows of the blueprint catalog); a step of the owner of fs-tool-release.
- [ ] Sorting by type: the storage contract has no such order (an order must run over pages); a card for the contract.
- [ ] Settings: `catalog/settings.toml` declares none; the root folder is the option `--root` and the default of the provider. Make the root and the trash name settings once the settings module takes them.
- [ ] `files.delete` finds the entry in the trash by walking its pages (O(trash)); ask the contract for "is this in the trash".
- [ ] Taking back of a change (the log), the change feed, `expect` (compare-and-set): not in this slice.
- [ ] Rights beyond the owner (groups, several persons): the local folder serves one person.
- [ ] Search (`files.search`), then join the kind `entry` to the set `records.read` and name it by `name` (the kit row `names-not-readable` wants get, list and search).
- [ ] Upload, search, S3, sharing, previews, versions; sensitive files.
- [ ] Windows: build and smoke test run in CI only; not tried by hand.
