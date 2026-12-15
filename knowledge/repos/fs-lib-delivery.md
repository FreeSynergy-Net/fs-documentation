---
type: Repo
title: "fs-lib-delivery"
description: "Library for outside sources and what they allow (cache, offline, prefetch) and the rules of a remote request; secrets only over https where the source record says."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-delivery
tags: [delivery, sources, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-delivery/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-delivery/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-delivery/blob/main/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
---

# fs-lib-delivery

## What it is

A small library, one crate `fs-delivery`: who a source is (without credentials), what it allows (cache, offline, prefetch) and the rules of a remote request. The feature `http` brings `HttpReach` and its range read. A secret goes only over https, only where the source record says (bearer, a named header, a query parameter), and never into an id, cache key, error, debug or log line. The numbers of the remote rules are profile data (`fs.delivery.remote.*`) with ceilings and floors in code. Code moved in from the old maps repo.

TLS uses one crypto provider, `aws-lc-rs`, set on each client and never as a process-wide default; the README names this as an exception to "pure Rust" because it needs a C toolchain for every target, to be swapped when an audited pure-Rust provider with ML-KEM exists.

## Contents

- `.cargo/`, `.github/`, `.gitignore`
- `CHANGELOG.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `crates/` (`fs-delivery`)

There is no `CHECKLIST.md` on `main`.

## Licence

MIT OR Apache-2.0 (`Cargo.toml`, README); both licence files at the top level.

## State

- Version: 0.0.1, not released. Default branch: `main` (head 85d37b2d, "Pin fs-kernel-types and fs-kernel-types-conformance 0.1.13 from the registry"). Last push: 2026-12-15T02:26:09Z.
- `fs-kernel-types` comes from the registry (0.1.13). The 0.7.0 interfaces crates are still git revisions (25fb5d99) in a development-only `[patch]` block that goes before any release.

## Open items

No checklist file on origin. Used by [fs-lib-tiles](fs-lib-tiles.md) (`DataVersion` is the one of this library) and [fs-module-map](fs-module-map.md).
