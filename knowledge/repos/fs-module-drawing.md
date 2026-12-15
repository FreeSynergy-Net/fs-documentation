---
type: Repo
title: "fs-module-drawing"
description: "Module drawing: vector drawings with a Drawing kind, shape objects, store, service and an SVG format crate on main; tag-prep branches (service unpublished, path bounds) not landed, no tag."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-drawing
tags: [drawing, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing/blob/7a08dd3f/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing/blob/7a08dd3f/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing/blob/9aa3a309/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing/blob/9aa3a309/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing/tree/unreviewed/tag-prep-b
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-module-drawing

## What it is

The module `drawing`: a drawing is a creative work stored as vector graphics (SVG as the exchange format) and a board is a collection of drawings. The core code of the old program fs-draw moves here; fs-draw becomes a description over this module.

On `main` (head 7a08dd3f, "Checklist: SVG tag gates and V1 cards from the review") five crates: `fs-drawing-module` (kind `Drawing` extends `CreativeWork`, shape objects behind one trait, exact decimal geometry, port `Drawings`), `fs-drawing-geometry`, `fs-drawing-store`, `fs-drawing-service` and `fs-format-svg` (the SVG format, an unpublished member behind our traits).

## Contents

At the head of `main`: `.cargo/`, `.github/`, `catalog/`, `crates/` (the five crates above), `texts/`, `CHANGELOG.md`, `CHECKLIST.md`, `README.md`, `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `LICENSE-APACHE`, `LICENSE-MIT`.

## Tag-prep branches (not landed)

- `unreviewed/tag-prep` (head 423b3fe0, "Tag prep 0.0.1: service unpublished (Option A), changelog heading with the working-version note, SVG gate reworded, V1 review card").
- `unreviewed/tag-prep-b` (head 9aa3a309, on top of it): "Path data bounds". `PathBounds` carries the longest path, the most commands and the most points as data (`data/limits.toml`: `max_path_length`, `max_path_commands`, `max_path_points`), each under a code floor no profile may raise (65536 characters, 16384 commands, 32768 points; stricter allowed, weaker refused); `PathData::parse` stops at the first overrun; hostile-input tests.
- Per that CHANGELOG, SVG import is NOT in 0.0.1: the service does not use `fs-format-svg` yet. Neither head is an ancestor of `main`.

## Licence

MIT OR Apache-2.0 (`Cargo.toml`); `LICENSE-APACHE` and `LICENSE-MIT` at the top level.

## State

- Version 0.0.1 in the tag-prep CHANGELOG; `main` still says "Unreleased"; no tag. `rust-version` 1.95; no `[patch]` block on `main` (verified on origin, 2026-12-15). Last push: 2026-12-15T18:42:46Z.
- Licence: MIT OR Apache-2.0 (`Cargo.toml`).

## Open items

`CHECKLIST.md` on `main` (7a08dd3f) holds 44 unchecked lines (not copied). First ones: MB-6, move the core code of fs-draw into this module (stage 1 is on branch `unreviewed/mb6-core-move`); SVG import and export; thumbnails and a renderer; the canvas component; board references. Tag gates from the review (on the tag-prep branch): one path grammar for edit commands and import, and tighten-only floors for the bounds of the SVG import before the first tag that ships it.
