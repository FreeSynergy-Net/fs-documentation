---
type: Repo
title: "fs-lib-geo"
description: "Library for calculations on WGS 84: strict geo: URI reading, GeoJSON geometry check, bounding box, distance and straight line; stores nothing; 0.0.1 tagged and served."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-geo
tags: [geo, maps, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-geo/blob/c3d51965/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-geo/blob/c3d51965/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-geo/blob/c3d51965/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-geo/blob/c3d51965/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-lib-geo/releases/tag/v0.0.1
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-lib-geo

## What it is

A small library, one crate `fs-geo`: strict reading of `geo:` URIs (RFC 5870), checking of GeoJSON geometries (RFC 7946), the bounding box (a box may cross the antimeridian), geodesic distance and the straight line between two points. It stores nothing, knows no places, draws nothing and plans no routes. Points are `GeoPoint` and distances are `Measure` of `fs-kernel-types`; it stands on the crates `geo`, `geojson` and (through the types crate) `geo-uri`, and none of their types is in the interface. Failures are coded; a conformance kit sits behind the feature `conformance`. Code moved in from the old maps repo.

## Contents

- `.cargo/`, `.github/`, `.gitignore`
- `CHANGELOG.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `crates/` (`fs-geo`)

There is no `CHECKLIST.md` on `main`.

## Licence

MIT OR Apache-2.0 (`Cargo.toml`, README); both licence files at the top level.

## State

- Version 0.0.1, tag `v0.0.1` at fa349dde (verified on origin). The crate `fs-geo` 0.0.1 is served in the registry (index entry `fs/-g/fs-geo` lists version 0.0.1, checked 2026-12-15).
- `main` is c3d51965, ahead of the tag: it adds the first `CHECKLIST.md` (checklist only). No `[patch]` block on `main`. Working version, only lightly tested, may change (CHANGELOG).
- Last push: 2026-12-15T18:17:48Z.

## Open items

`CHECKLIST.md` on `main` (c3d51965), unchecked lines:

- [ ] A full review and mutation tests of the `geo:` URI and GeoJSON readers (hostile input) before V1.
- [ ] Decide with the places contract whether `Latitude`, `Longitude` and `Bounds` move to a shared kernel type; until then they stay here.

Used by [fs-module-map](fs-module-map.md).
