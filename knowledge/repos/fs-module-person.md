---
type: Repo
title: "fs-module-person"
description: "The module person: the one person of an installation (the anchor, an ActivityStreams Person with its urn:uuid id) with its profiles as JSContact cards, served as a module service with its form source; workspace 0.9.0, tag v0.8.0."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-person
tags: [module, person, profile]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-person/blob/9bef5ee/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-person/blob/9bef5ee/CHANGELOG.md
generated: {by: "process:c8-okf-module-pages", at: "2026-12-24T13:49:34Z"}
verified:
  - {by: "process:c8-okf-measured-at-origin", at: "2026-12-24T13:52:36Z"}
---

# fs-module-person

## What it is

The module that keeps THE person of this installation: one anchor (an ActivityStreams 2 `Person`, id a `urn:uuid`) and its profiles (JSContact cards). It is served as a module service with its form source, one process per person.

## Crates (workspace 0.9.0 at origin/main 9bef5ee)

- `fs-person`: the module core (the anchor and its profiles).
- `fs-person-service`: the module as a service of FreeSynergy (one process per person, serving the form source of the module person).
- `fs-person-ai`: the AI section of a person-kind actor: the AI settings (holder, transport, model, role) as their own objects.

## State

- The newest tag is `v0.8.0`; the workspace is already 0.9.0 on `main`. The README still speaks of "version 0.0.1, the first shipped module" (stale).
- Root files: `commands.toml` (the sheet), `catalog/`, `texts/`, `metainfo.xml`. The package is the RPM `fs-module-person` built by CI with `fs-blueprint package module`.

## Open items

The list is `CHECKLIST.md` in the repo.
