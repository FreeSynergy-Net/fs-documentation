---
type: Repo
title: "fs-lib-delivery"
description: "Library for outside sources and what they allow (cache, offline, prefetch) and the rules of a remote request; secrets only over https; 0.0.1 tagged and served."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-delivery
tags: [delivery, sources, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-delivery/blob/d1be5c75/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-delivery/blob/d1be5c75/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-delivery/blob/d1be5c75/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-delivery/blob/d1be5c75/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-lib-delivery/releases/tag/v0.0.1
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-lib-delivery

## What it is

A small library, one crate `fs-delivery`: who a source is (without credentials), what it allows (cache, offline, prefetch) and the rules of a remote request. The feature `http` brings `HttpReach` and its range read. A secret goes only over https, only where the source record says (bearer, a named header, a query parameter), and never into an id, cache key, error, debug or log line. The numbers of the remote rules are profile data (`fs.delivery.remote.*`) with ceilings and floors in code. Code moved in from the old maps repo.

TLS uses one crypto provider, `aws-lc-rs`, set on each client and never as a process-wide default; the README names this as an exception to "pure Rust" because it needs a C toolchain for every target, to be swapped when an audited pure-Rust provider with ML-KEM exists.

## Contents

- `.cargo/`, `.github/`, `.gitignore`
- `CHANGELOG.md`, `CHECKLIST.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `crates/` (`fs-delivery`)


## Licence

MIT OR Apache-2.0 (`Cargo.toml`, README); both licence files at the top level.

## State

- Version 0.0.1, tag `v0.0.1` at d65a2f78 (verified on origin). The crate `fs-delivery` 0.0.1 is served in the registry (index entry `fs/-d/fs-delivery` lists version 0.0.1, checked 2026-12-15).
- `main` is d1be5c75, ahead of the tag (tag-prep head d65a2f78 is an ancestor of it): "fs-delivery: dev-dependency fs-settings 0.8.1". No `[patch]` block on `main`. Working version, only lightly tested, may change (CHANGELOG).
- Last push: 2026-12-15T17:42:08Z.

## Open items

`CHECKLIST.md` on `main` (d1be5c75) holds open cards (not copied), among them: texts of the new codes (SC-3), a public `LicenseName::keys()` from the interfaces repo, mirrors (`endpoints()` beside `endpoint()`), and the install/clone cells of `Terms` (both refused until the cell exists).

Used by [fs-lib-tiles](fs-lib-tiles.md) (`DataVersion` is the one of this library) and [fs-module-map](fs-module-map.md).
