---
type: Repo
title: "fs-module-resource"
description: "Module resource: the one stock authority; the port Stock (hold, release, held, sweep) and the service crate are on main; no tag."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-resource
tags: [resource, stock, module]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-resource/blob/803a5062/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-resource/blob/803a5062/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-resource/blob/803a5062/CHANGELOG.md
generated: {by: "process:okf-round8", at: "2026-12-15T12:00:00Z"}
---

# fs-module-resource

## What it is

The resource module: what we have (things, rooms, material), who has time, what we need and who offers it. It is meant to be the ONE stock authority: a market intent or a recipe that needs stock tells this module what to hold and gets yes or not enough.

The port `Stock` has four operations: `hold`, `release`, `held`, `sweep`. A hold is idempotent on its key (`HoldKey`). The item is a `SpecificationRef` and the amount is a `Measure` (whole and positive, in the unit of the stocked resource). A refused hold names a number only if the seller shows stock. Every hold ends at its window, so a hold nobody released expires.

The code of the legacy booking (resources, reservations, capacity, needs and offers, the pure sweep arithmetic) was moved in from the old program repo `fs-resources` (commit 307e45a8). Products and product groups are planned kinds over the resource-specification kit (open card).

## Contents

On `main` (head 803a5062):

- `.cargo/`, `.config/`, `.github/`
- `CHANGELOG.md`, `CHECKLIST.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `catalog/` (`commands.json`: `resource.stock.hold|release|held`)
- `crates/`: `fs-resource-module` (model, state, sweep, the store-backed repository, the port `Stock`) and `fs-resource-service` (the module core behind the door with the owner-only rules, forms `single-record@1.2.0`, a sweeper that lets expired holds go every 60 seconds)
- `metainfo.xml`, `texts/`

The service crate passes the module contract suite `module_v1` at level 1 (0 failures, 90 rows checked, the rest skipped with a reason). The README on `main` still lists only the module crate (out of date).

## Licence

MIT OR Apache-2.0 (dual; `LICENSE-APACHE` and `LICENSE-MIT` at the top level). GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (changelog heading), no tag; "working version, only lightly tested, may change" per the README. `release.yml` is kind module naming `fs-resource-service`; only the plan probe ran locally, the first CI run on a tag is open.
- Default branch per GitHub: `unreviewed/init`; the files above are read from `main`.
- A hold makes no record id of its own. The legacy capability ids (`resource.create` ...) are not served yet. A hold is not yet logged for taking back (`revert` is `not-revertible`).
- Race handling is an interim: write then verify never oversells, but when two writers race for the last unit it may answer a false "not enough" to both. A conditional write in the object store is the open card.
- The `[patch]` block of the workspace is development only.
- Last push: 2026-12-15T10:08:45Z.

## Open items

Unchecked lines of `CHECKLIST.md` at 803a5062; the first ones verbatim:

- [ ] A real link from a shared Product (`SpecificationRef`) to the seller's resource: today the target of the reference IS the `urn:uuid:` of the resource (interim).
- [ ] Kind `Product` extends `RESOURCE_SPECIFICATION` (`gtin`, `sku`, `mpn`, `brand`), kind `ProductGroup` extends `Product` (`variesBy`, `productGroupID`), declared on the module sheet (planned, not built).
- [ ] fs-objects (card there): a conditional put or one write transaction (compare-and-set); then `stock_port.rs` replaces write-then-verify, which is the INTERIM.
- [ ] Port kit: a conformance kit of the port `Stock`, run by every implementor (today only `ResourceRepo`).
- [ ] Market side (not this repo): `IntentQuantity::commit` delegates to `Stock::hold` through the door for stocked intents.
- [ ] Program side: fs-resources becomes a pure description over this module (zero own code, section 12); the legacy repo is not changed here.

More lines (typed units, `Gtin` scope, shared Products from an open catalog import, a replay comparing the item kind, the `[patch]` removal) are in the file.
