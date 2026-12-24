---
type: Repo
title: "fs-kernel-rpc"
description: "The runtime of the one way programs talk to each other: the shared server and client side of every interface contract over a Unix socket or a named pipe, with the rights answer, the module service parts and the way port; nine crates, fs-rpc 0.17.0 the door."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-kernel-rpc
tags: [rpc, door, kernel, sockets]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-rpc/blob/624b975/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-rpc/blob/624b975/CHANGELOG.md
generated: {by: "process:c8-okf-kernel-pages", at: "2026-12-24T13:00:00Z"}
verified:
  - {by: "process:c8-okf-measured-at-origin", at: "2026-12-24T14:30:00Z"}
---

# fs-kernel-rpc

## What it is

The shared server and client side of every interface contract of fs-kernel-interfaces: each program serves its contract the same way (one socket, one set of limits, one rights answer), so a program's server only translates its own methods and every client behaves the same. The repo holds only the runtime; the contracts stay in fs-kernel-interfaces and the object store in fs-kernel-objects.

## Crates (versions at origin/main 624b975)

- `fs-rpc` 0.17.0: the door (server, client, handshake, guards, seat, rights, reconnect, the single-instance rule, the heartbeat, the data folder check).
- `fs-kernel-way` 0.15.1: the way port (Way, Listener, Link, the address, the Null way) and who is on the other end.
- `fs-kernel-trusted-path` 0.14.6: is this path the system's (owned by the system owner, nobody else can write it, no link on the way).
- `fs-kernel-rights` 0.16.0: the rights answer every module shares (only the owner, on a living connection, as a person).
- `fs-record-words` 0.16.0: the shared write words of every record kind (create, update, delete, restore, purge), written once as objects.
- `fs-kernel-service-kit` 0.16.0 and `fs-kernel-service-shell` 0.16.2: the parts every module service shares and how it starts (its words, the sample, the data folder, the socket, the stop signal).
- `fs-kernel-providers` 0.15.0: which installed, system-checked module folder provides which kind (read only).
- `fs-kernel-rpc-module-client` 0.16.0: the client side of a module service, with the limits and cleaning of what an answer may carry.

## State

- The newest tag is `fs-kernel-service-shell-v0.16.2`; the README still says "Current version 0.12.0" (stale).
- A split is decided and in preparation (OS code leaves for `fs-os-linux` and `fs-os-windows`, the rest is renamed to the guards: `fs-kernel-guards` 0.18.0 with `fs-kernel-guards-client`); until it lands and is tagged this page keeps the current names. Plan: `ideas/PAPER-rpc-split-c8-2026-12-23.md` and `ideas/PAPER-gate-rename-consumers-2026-12-24.md` (internal, not linked).

## Open items

The list is `CHECKLIST.md` in the repo.
