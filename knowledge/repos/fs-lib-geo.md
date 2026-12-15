---
type: Repo
title: "fs-lib-geo"
description: "Library for calculations on WGS 84: strict geo: URI reading, GeoJSON geometry check, bounding box, distance and straight line; stores nothing."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-geo
tags: [geo, maps, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-geo/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-geo/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-geo/blob/main/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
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

- Version: 0.0.1, not released. Default branch: `main` (head 7fd0605b, "Pin fs-kernel-types and fs-kernel-types-conformance 0.1.13 from the registry"). Last push: 2026-12-15T02:26:09Z.
- The development-only `[patch]` block is gone from `main`; the dependency on the types crate comes from the registry.

## Open items

No checklist file on origin. Used by [fs-module-map](fs-module-map.md).
