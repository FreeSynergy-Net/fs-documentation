---
type: Repo
title: "fs-files"
description: "Program files: keeps files and folders on fs-store, with the bytes in a local folder or in S3-compatible storage."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-files
tags: [files, program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-files/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-files/blob/main/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:59:24Z"}
---

# fs-files

## What it is

FreeSynergy Files looks after files and folders. Other programs refer to a file by its id and never see a path; the bytes sit in an ordinary local folder under their real names (default backend) or in S3-compatible storage. The repo holds a Rust workspace of its own under `crates/` (`fs-files-core`, `fs-files-types`, `fs-files-server`, `fs-files-app`, `fs-files`).

## Contents

- `.cargo/`
- `.fs-rules.toml`
- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `Cargo.lock`
- `Cargo.toml`
- `DESIGN.md`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `clippy.toml`
- `conventions/`
- `crates/`
- `scripts/`
- `temp/`
- `todo/`

## Licence

`LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. The README states "MIT OR Apache-2.0" and `Cargo.toml` has `license = "MIT OR Apache-2.0"`. GitHub's detector reports Apache-2.0 only (`licenseInfo`).

## State

- Version: 0.0.11 (`Cargo.toml` workspace). The README says "Version 0.0.10 (in progress). Latest tag: v0.0.9"; the two are not reconciled on origin.
- Default branch: `main`.
- Last push: 2026-12-08T23:21:31Z.

## Open items

No checklist file on origin.
