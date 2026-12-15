---
type: Repo
title: "fs-module-map"
description: "Module map: saved maps with ordered layers and offline map regions with their state; main has the kinds and layer objects, store and service are on branches."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-map
tags: [map, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-map/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-map/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-map/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-map/blob/unreviewed/mp3-region/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-map/blob/unreviewed/mp3-region/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-map/blob/unreviewed/mp3-region/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
---

# fs-module-map

## What it is

The module `map`: what a person has decided about looking at a map. It keeps saved maps (a start view, ordered layers, a style by name, who may see it) and the wish for offline map regions with their state. It does not hold places (module `place`), tile bytes or sources (`fs-lib-tiles`), terms of a source (`fs-lib-delivery`), geometry (`fs-lib-geo`) or any drawing (the map component). The standard behind a saved map is OGC OWS Context (OGC 14-055); inside it is stored as ActivityStreams 2, OWS Context is only for later import and export.

Kinds: `Map` (one AS2 record with inline `MapLayer` objects) and `OfflineRegion`.

- Layers are objects behind one trait `Layer`: `TilesLayer` and `PlacesLayer` exist; a new layer kind is a new object and the others stay untouched.
- Region states are objects behind one trait `RegionState`: Planned, Downloading, Ready, Failed, Cancelled. A state says what it allows and what it becomes; a table in the kit checks every state against every action.
- Owner only: the service sits behind the door with the rule `OwnerOnly`, and a store sees only the maps of the person it acts for.
- Privacy line (from the checklist): where a person is and what they care about is sensitive; the records are to be marked sensitive once an encrypted object store exists (open item, before V1).

## Contents

On `main` (head 78ae396b, slice MP-1b):

- `.cargo/`, `.config/`, `.github/`
- `CHANGELOG.md`, `CHECKLIST.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `crates/` (`fs-map-module`)
- `texts/`

The branch `unreviewed/mp3-region` (head b7814c45) adds the crates `fs-map-store` (the port over the object model) and `fs-map-service` (the module as a service, seven commands, forms rows and single-record), the `catalog/` folder and the bodies of `OfflineRegion` with the five state objects (slice MP-3a).

## Licence

MIT OR Apache-2.0, per `Cargo.toml` (`[workspace.package] license`) and the README. `LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (`Cargo.toml`), not released.
- Default branch per GitHub: `unreviewed/mp1a-init`. The first `main` commit is 78ae396b (MP-1b: bodies of `Map`, `TilesLayer`, `PlacesLayer` and the layer registry, texts en and de, the kit). The README on `main` still says "slice MP-1a".
- On the branch `unreviewed/mp3-region`: store, service and region bodies (MP-1c, MP-3a); MP-3b (store and commands for regions) and MP-3c (service wiring) are open; there is no delete command yet.
- The `[patch]` block of the workspace is development only and goes before any release.
- Last push: 2026-12-15T02:54:25Z.

## Open items

Unchecked lines of `CHECKLIST.md` on `main`, first ones verbatim:

- [ ] MP-1c: the store over the object model (fs-objects), the catalog (`commands.json`, `types.bin`, texts). Full review before a tag (rights, audience, privacy).
- [ ] MP-1d: the service on the module kit (`ServiceStart`, `OwnerOnly`, `type_registry()`). Full review before a tag.
- [ ] MP-2: `PlacesLayer` as a stored query only (kind, group, area); the viewer resolves it with the viewer's own rights, this module never asks the place module.
- [ ] MP-3: `OfflineRegion` with its states; `plan` counts tiles only (no source, no request); progress arrives as the module's own commands (`region.progress`, `region.finished`). Module review.
- [ ] MP-6: import and export of OWS Context (OGC 14-055). The import is untrusted foreign JSON: size, layer count and depth limits come from data.

More lines (later layer kinds such as GeoJSON and WFS, the Tour record, the sharing profile, the drawer registry in the map component) are in the file. Not done on `main`: `SourceName` already lives in `fs-tiles` (see [fs-lib-tiles](fs-lib-tiles.md)); the card to point this crate at it is still unchecked.
