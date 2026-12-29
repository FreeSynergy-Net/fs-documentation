---
type: Repo
title: "fs-module-catalog"
description: "Module catalog: sources and signed catalog files."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-catalog
tags: [module, catalog]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-catalog/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-catalog/blob/main/CHECKLIST.md
generated: {by: "claude-sonnet-5-5 (repo page writer), read from origin", at: "2026-12-21T12:00:00Z"}
---

# fs-module-catalog

## What it is

Keeps sources (the built-in reference source is the Catalog repo, can be switched off, never removed), the serial memory, and the one flow `CatalogReader` that reads a signed catalog and fails closed. Default sources are data (`sources.toml`). Commands: `source.add/enable/remove/refresh`, `schedule.set/off`. No signature code of its own (that lives in `fs-signing-openpgp`).

## State

- main 44eeb3a4 (21.12.2026), last tag v0.10.2; the next tag is 0.11.0 (breaking: default-source constants removed, marked in CHANGELOG).
- Licence: MIT OR Apache-2.0.

## Open items

See `CHECKLIST.md` of the repo (read from origin, never copied here).
