---
type: Repo
title: "fs-module-broadcast"
description: "Broadcast module: a live stream as an event with a source and targets; relay, store and service moved in from the old program; a platform channel as target kind is a card."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-broadcast
tags: [broadcast, module, relay]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-broadcast/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-broadcast/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-broadcast/blob/main/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
---

# fs-module-broadcast

## What it is

The broadcast module: a broadcast (a live stream) is an event with a source (a stored work or a live input) and targets. The relay, server and core code of the old program fs-broadcast moved here by responsibility (stage 1, a plain move). Four crates: `fs-broadcast-module` (kinds, rules, ports), `fs-broadcast-store` (ports over a private store without an activity log; publisher-key hashes and target keys never go into logged objects, logs, errors or exports), `fs-broadcast-relay` (RTMP in, RTMP/RTMPS out, FLV recording; a security crate) and `fs-broadcast-service` (the module as a service with the commands `stream.list/get/create/rename/stop/delete/rotate-key` and `target.add`). The publisher key of a new or rotated stream is handed over once. Only the module's own relay is a target for now; real targets (stream services) come as connection packages after the vault review.

## Contents

- `.cargo/`, `.config/`, `.github/`
- `CHECKLIST.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `catalog/`, `crates/` (the four crates above), `texts/`

## Licence

MIT OR Apache-2.0 (`Cargo.toml`); both licence files at the top level.

## State

- Version: 0.0.1, "working version, only lightly tested, may change". Default branch: `main` (head 359c856c). Last push: 2026-12-15T01:10:18Z.
- Known gaps (README): only some commands exist; a restart before the owner read the key forgets it; some smaller limits are still code defaults.
- The relay is a security crate: one normal review before landing, full test, review and mutation tests before V1.

## Open items

A new card on `main` (15.12.2026), verbatim:

- [ ] After CN-1: a platform channel or mailing list as a broadcast TARGET kind (one more kind behind the target trait, limits as a profile per the connection contract of fs-kernel-interfaces; the plan is in internal working papers, not public)

So a platform channel becomes one more kind behind the target trait once the common connection base exists. Other open lines include the vault door for the key store, stage 2 after `fs-kernel-types` 0.1.13 (the kind `BroadcastEvent`, the licence check, the media kinds) and the Windows runner steps; see the file.
