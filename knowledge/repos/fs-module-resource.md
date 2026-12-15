---
type: Repo
title: "fs-module-resource"
description: "Module resource: the one stock authority; the port Stock (hold, release, held, sweep) over specification references and measures; the service crate is on a branch."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-resource
tags: [resource, stock, module]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-resource/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-resource/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-resource/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-resource/blob/unreviewed/slice2/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-resource/blob/unreviewed/slice2/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
---

# fs-module-resource

## What it is

The resource module: what we have (things, rooms, material), who has time, what we need and who offers it. It is meant to be the ONE stock authority: a market intent or a recipe that needs stock tells this module what to hold and gets yes or not enough.

The port `Stock` has four operations: `hold`, `release`, `held`, `sweep`. A hold is idempotent on its key (`HoldKey`). The item is a `SpecificationRef` and the amount is a `Measure` (whole and positive, in the unit of the stocked resource). A refused hold names a number only if the seller shows stock. Every hold ends at its window, so a hold nobody released expires.

The code of the legacy booking (resources, reservations, capacity, needs and offers, the pure sweep arithmetic) was moved in from the old program repo `fs-resources` (commit 307e45a8). Products and product groups are planned kinds over the resource-specification kit (open card).

## Contents

On `main` (head e4db268d):

- `.cargo/`, `.config/`, `.github/`
- `CHANGELOG.md`, `CHECKLIST.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `catalog/` (`commands.json`: `resource.stock.hold|release|held`)
- `crates/` (`fs-resource-module`: model, state, sweep, the store-backed repository, the port `Stock`)
- `metainfo.xml`, `texts/`

The branch `unreviewed/slice2` adds the service crate `fs-resource-service` (the module core behind the door with the owner-only rules, forms, a sweeper that lets expired holds go every 60 seconds); it passes the module contract suite at level 1. Not yet on `main`.

## Licence

MIT OR Apache-2.0 (dual; `LICENSE-APACHE` and `LICENSE-MIT` at the top level). GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (changelog heading), "working version, only lightly tested, may change" per the README.
- Default branch per GitHub: `unreviewed/init`; the files above are read from `main`.
- Race handling is an interim: write then verify never oversells, but when two writers race for the last unit it may answer a false "not enough" to both. A conditional write in the object store is the open card.
- The `[patch]` block of the workspace is development only.
- Last push: 2026-12-15T02:17:01Z.

## Open items

Next on the branch `unreviewed/slice2` (service crate done there); unchecked lines of `CHECKLIST.md` on `main`, verbatim:

- [ ] NEXT SLICE 2 (after the port to fs-objects 0.2 / fs-kernel-interfaces 0.7 and the stand-in types): the service crate `fs-resource-service` (`ModuleCore` adapter of fs-kernel-module, forms, texts, composition root) and the conformance kit run by every implementor of `Stock`; `release.yml` is kind library until the service crate exists; then switch it back to kind module naming `fs-resource-service`.
- [ ] Kind `Product` extends `RESOURCE_SPECIFICATION` (`gtin`, `sku`, `mpn`, `brand`), kind `ProductGroup` extends `Product` (`variesBy`, `productGroupID`), declared on the module sheet; price, stock, condition and place stay in the seller's resource (T3, T4).
- [ ] Program side: fs-resources becomes a pure description over this module (zero own code, section 12); the legacy repo is not changed here.
