---
type: Repo
title: "fs-lib-tiles"
description: "Library for map tiles in four crates: sources, PMTiles, disk cache and offline region packages; 0.0.1 tagged, not yet served in the registry."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-tiles
tags: [tiles, maps, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/blob/0d3eb5d3/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/blob/0d3eb5d3/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/blob/0d3eb5d3/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/blob/0d3eb5d3/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-lib-tiles/releases/tag/v0.0.1
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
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

- Version 0.0.1, tag `v0.0.1` at 0d3eb5d3 (verified on origin); `main` is the same commit (tag-prep: changelog heading with the working-version note). Last push: 2026-12-15T18:27:17Z.
- NOT served yet: the registry index has no entry for `fs-tiles` (the folder `fs/-t` of fs-crates lists no `fs-tiles`, checked 2026-12-15). The tag exists; the CI publish has not produced an index row.
- `SourceName` (commit 3c1fc01f) and the repin branches (3ed69a37) are ancestors of `main`; no `[patch]` block on `main`. Working version, only lightly tested, may change (CHANGELOG).
- `rust-version` 1.99, above the project floor (open card).

## Open items

`CHECKLIST.md` on `main` (0d3eb5d3), open cards (not copied): the `rust-version` reason; reader bodies behind `ReaderKind` (`pmtiles-file`, `pmtiles-http`, `xyz`, `wmts`, `wms`, `vector-tiles`); TOML import/export of `TileSourceRecord`; the shipped default chain profile; a reprojecting adapter; and a full review with mutation tests of `fs-tiles-pmtiles`, `-cache` and `-region` before V1.

Used by [fs-module-map](fs-module-map.md) (saved maps, offline regions), with [fs-lib-geo](fs-lib-geo.md) and [fs-lib-delivery](fs-lib-delivery.md).
