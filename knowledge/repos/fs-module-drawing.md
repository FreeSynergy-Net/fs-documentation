---
type: Repo
title: "fs-module-drawing"
description: "Module drawing: vector drawings; first read-only slice (list and open one drawing) on a branch, not landed."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-drawing
tags: [drawing, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing/blob/main/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:59:24Z"}
---

# fs-module-drawing

## What it is

Description only: the default branch holds a README and a checklist, no code. Per the README, a drawing is a creative work stored as vector graphics (SVG as the format) and a board is a collection of drawings; the core code of the old program fs-draw is to move here, and the program fs-draw becomes a description over this module. First slice D1 is built on a branch (not landed).

## Contents

- `CHECKLIST.md`
- `README.md`

## Branch state

- Branch `unreviewed/d1-drawing-kind`, head b03a0952 (not landed): kind `Drawing` extends `CreativeWork`; shape objects (rect, ellipse, line, path, text, group) behind one trait; exact decimal geometry, styles by name; four sample drawings as data; service with `drawing.list` and `drawing.get`, owner only. Editing, SVG exchange, the move of the old fs-draw engine and the canvas component are open cards.

## Licence

Not stated: no LICENSE file on origin, the README names none, and GitHub's `licenseInfo` is null.

## State

- Version: not stated (no `Cargo.toml`).
- Default branch: `main`.
- Last push: 2026-12-14T01:36:03Z.

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] MB-6: MOVE the core code of fs-draw into this module (code and tests move; fs-draw is re-made as a pure description) - waits for MB-0 (stock) and MB-1 (trait review)
- [ ] licence files like the sibling repos
