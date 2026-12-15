---
type: Repo
title: "fs-module-map"
description: "Module map: saved maps with ordered layers and offline map regions with their state; slices MP-1a to MP-3 landed on main (module, store and service crates); no tag."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-map
tags: [map, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-map/blob/f7318c69/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-map/blob/f7318c69/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-map/blob/f7318c69/CHANGELOG.md
generated: {by: "process:okf-round8", at: "2026-12-15T12:00:00Z"}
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

On `main` (head f7318c69):

- `.cargo/`, `.config/`, `.github/`
- `CHANGELOG.md`, `CHECKLIST.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `catalog/` (`commands.json`, `forms.json`)
- `crates/`: `fs-map-module` (names, traits, `Map`, layers, `OfflineRegion` with the five state objects, the ports `Maps` and `Regions` with memory stores, the kits), `fs-map-store` (the ports over the object model), `fs-map-service` (the module as a service behind the door, owner only)
- `texts/`

## Licence

MIT OR Apache-2.0, per `Cargo.toml` and the README. `LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (`Cargo.toml`), not released, no tag.
- Landed: MP-1b (bodies), MP-1c (store, catalog, service) and MP-3 (a to c: region bodies, the port `Regions` with memory and object store, the commands `region.*`, service wiring). No delete command for maps yet.
- Honest limit: the composition root uses `NoFiles` (the files seam `StatByRef` is a temporary mirror of a method storage does not have yet), so NO region can be finished until the real adapter exists.
- Default branch per GitHub: still `unreviewed/mp1a-init`; `main` exists and is the head named here.
- Two `fs-objects` versions in the lock (0.2.1 from the person pin, 0.3.0 here): the checklist card to drop the person git pin once person 0.7.0 is in the registry (tried 15.12.2026, 18 errors with the old person rev) is open.
- The `[patch]` block is development only and goes before any tag; a full review (rights, privacy, files) is due before the tags of MP-1c and MP-1d.
- Last push: 2026-12-15T11:30:02Z.

## Open items

Unchecked lines of `CHECKLIST.md` at f7318c69; the first ones verbatim:

- [ ] MP-1a: the interface commit (traits and types, `todo!()` bodies) is reviewed by an Opus trait review before any body is written.
- [ ] BEFORE V1: mark the map records as sensitive (ADR 0029: where a person is and what they care about) once an encrypted object store exists.
- [ ] An owner query in fs-objects: `ObjectMaps` reads all maps of the type and filters by owner in memory.
- [ ] MP-2: `PlacesLayer` as a stored query only (kind, group, area); the viewer resolves it with the viewer's own rights, this module never asks the place module.
- [ ] MP-6: import and export of OWS Context (OGC 14-055). The import is untrusted foreign JSON: size, layer count and depth limits come from data.
- [ ] `SourceName` moves to `fs-tiles` (its home, separate branch there); then the one re-export line in `lib.rs` points to it (see [fs-lib-tiles](fs-lib-tiles.md)).
- [ ] When person v0.7.0 is served in the registry: drop the person git pin and move the rpc family to registry 0.7.0; the lock is then back to one `fs-objects`.

More lines (the `type_registry()` and `types.bin` of the service, the real files adapter, `region.remove` telling the host through the change feed, a form for regions, later layer kinds, the Tour record) are in the file.
