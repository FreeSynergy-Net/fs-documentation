---
type: Repo
title: "fs-module-setting"
description: "The module setting: keeps the settings and profiles of one person or instance in the database and serves them under the contract settings; meant to be the only place that writes settings to disk; workspace 0.12.0, tag v0.12.0."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-setting
tags: [module, setting, profiles]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-setting/blob/7a99378/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-setting/blob/7a99378/CHANGELOG.md
generated: {by: "process:c8-okf-module-pages", at: "2026-12-24T14:10:00Z"}
verified:
  - {by: "process:c8-okf-measured-at-origin", at: "2026-12-24T14:30:00Z"}
---

# fs-module-setting

## What it is

Keeps the settings and profiles of one person (or of one instance) in the object store and serves them under the contract `settings`. It is meant to be the only place that writes settings to disk. The crate `fs-setting` was moved here from the program `fs-settings`.

## Crates (workspace 0.12.0 at origin/main 7a99378)

- `fs-setting`: the settings database (object-store setting tables) behind the store ports of the `fs-settings` library.
- `fs-setting-service`: the settings service (the contract `settings` and the form source on one seat, the owner from the module's own place).
- `fs-settings-rpc`: the client side `RpcSettingsStore` (the port `SettingsStore` over the contract) and the server side. This crate and its `Rpc*` types are on the retired list of the rpc to guards rename (internal paper `ideas/PAPER-gate-rename-consumers-2026-12-24.md`) and die with that wave.

## State

- The newest tag is `v0.12.0`. The README still says "0.7.0, the first version of this repository" (stale).

## Open items

The list is `CHECKLIST.md` in the repo.
