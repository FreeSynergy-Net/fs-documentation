---
type: Repo
title: "fs-lib-tiles"
description: "Library for map tiles in four crates: which tiles an area needs, where they come from, a disk cache and offline region packages; SourceName is on main."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-tiles
tags: [tiles, maps, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/blob/main/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/blob/unreviewed/types-0113/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
---

# fs-lib-tiles

## What it is

A library for map tiles: which tiles an area needs, where they come from and in which order sources are asked. Code moved in from the old maps repo. Four crates:

- `fs-tiles` (no I/O): tile ids, zoom ranges, coverage in Hilbert order, the trait `TileSource` with `TileChain`, limits as profile data (`fs.tiles.limit.*`, ceilings in code), the conformance kit. `SourceName`, the checked name of a source in the host's source list (lower kebab, 1 to 48 characters), is on `main` (commit 3c1fc01f); it is not the `SourceId` of `fs-delivery`.
- `fs-tiles-pmtiles`: PMTiles v3 archives from a file or over HTTP, with limits on what an archive can make us read; a writer for archives.
- `fs-tiles-cache`: a disk cache as a decorator around any source; a source whose terms forbid caching is neither read from nor written to disk.
- `fs-tiles-region`: an area of a source into one offline package, refused when the terms of the source forbid loading ahead or offline use.

## Contents

- `.cargo/`, `.github/`, `.gitignore`
- `CHANGELOG.md`, `CHECKLIST.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `crates/` (`fs-tiles`, `fs-tiles-pmtiles`, `fs-tiles-cache`, `fs-tiles-region`)

## Licence

MIT OR Apache-2.0 (`Cargo.toml`, README); both licence files at the top level.

## State

- Version: 0.0.1, not released. Default branch: `main` (head 3c1fc01f). Last push: 2026-12-15T03:04:17Z.
- Pins on `main`: the workspace still points `fs-kernel-types` at a git revision (the 0.1.11 line) through a development-only `[patch]` block. The branch `unreviewed/types-0113` (head e0df7c02) pins `fs-kernel-types` 0.1.13 from the registry and keeps only the 0.7.0 interfaces as git revisions; it is not on `main`. The branch `unreviewed/repin-070` is the earlier repin to the 0.7.0 interfaces line.
- `rust-version` is 1.99, above the project floor.

## Open items

From `CHECKLIST.md` on `main`, verbatim:

- [ ] rust-version 1.99 of this lib (`Cargo.toml`, `[workspace.package]`) is above the floor 1.95 (CI toolchain 1.99.1): needs a reason or a lower value.

Used by [fs-module-map](fs-module-map.md) (saved maps, offline regions), with [fs-lib-geo](fs-lib-geo.md) and [fs-lib-delivery](fs-lib-delivery.md).
