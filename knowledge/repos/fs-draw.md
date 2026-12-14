---
type: Repo
title: "fs-draw"
description: "Program draw: a whiteboard where several people change one board and changes merge per property; drawing in the window not yet possible."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-draw
tags: [draw, program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-draw/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-draw/blob/main/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:59:24Z"}
---

# fs-draw

## What it is

An endless board with pages, shapes, text, connectors and pen strokes; two people's changes to one board are merged property by property. The latest tag `v0.0.2` holds the basics per the README: a window (frontend `simple`), a server that lists, makes, renames and deletes boards over a local socket (contract `whiteboard.capnp`, a draft), and the engine `fs-draw-core`. Drawing in the window is not yet possible, and nothing yet sends changes between devices. The repo holds a Rust workspace of its own under `crates/`.

## Contents

- `.cargo/`
- `.fs-lock-sources.toml`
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
- `packaging/`
- `scripts/`
- `temp/`
- `todo/`

## Branch state

- Branch `unreviewed/p1-description`, head 2a3ed17 (not landed): the program as a pure description over the module drawing (forms for the list and one drawing, a menu description with 46 items of which 2 are enabled, texts in German and English, packaging with the generic `fs-draw` launcher, no samples of its own). The legacy code stays on `main` until the engine moves into the module; the branch deletes the 138 Rust files of the old engine (history keeps them). Conditions: the engine move copies `fs-draw-core` from commit fe521c79 (tag v0.0.2), and there is no tag or release of fs-draw before the drawing module can edit, so the old editor is not replaced by a read-only viewer.

## Licence

`LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. The README and `Cargo.toml` (`license = "MIT OR Apache-2.0"`) state MIT OR Apache-2.0. GitHub's detector reports Apache-2.0 only.

## State

- Version: 0.0.2 (`Cargo.toml` workspace; the README names `v0.0.2` as the latest tag).
- Default branch: `main`.
- Last push: 2026-12-08T12:35:41Z.

## Open items

No checklist file on origin.
