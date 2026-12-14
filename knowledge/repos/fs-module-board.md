---
type: Repo
title: "fs-module-board"
description: "Module board: a stored arrangement of objects of any kind in columns and lanes; working version, not released."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-board
tags: [board, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/blob/main/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:59:24Z"}
---

# fs-module-board

## What it is

The board module: a stored arrangement of objects of any kind in columns and lanes; a board holds references, never the objects. Per the README it is a working version, not for end users: the crate `fs-module-board` holds the model, the hand order and the repository over `fs-objects`, and `fs-module-board-service` serves the contract `board.capnp` and the form `cards-in-columns`, with commands such as `board.create`, `card.move` and the `lane.*` set. Nothing is released yet, and the README says the MSI is not proven for this module.

## Contents

- `.cargo/`
- `.fs-rules.toml`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `Cargo.lock`
- `Cargo.toml`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `catalog/`
- `clippy.toml`
- `commands.toml`
- `crates/`
- `metainfo.xml`
- `texts/`

## Licence

`LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. The README and `Cargo.toml` (`license = "MIT OR Apache-2.0"`) state MIT OR Apache-2.0. GitHub's detector reports Apache-2.0 only.

## State

- Version: 0.1.0 (`Cargo.toml` workspace).
- Default branch: `main`.
- Last push: 2026-12-14T16:10:49Z.

## Open items

No checklist file on origin.
