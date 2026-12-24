---
type: Repo
title: "fs-kernel-object-host"
description: "The one shared host that serves any object kind described as data: create, edit, delete, restore and list written once with no module code, over the object store, with the rights left to the shared door; crate fs-object-host, v0.5.1 tagged."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-kernel-object-host
tags: [object-host, kernel, kinds]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-object-host/blob/b8c2fd7/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-object-host/blob/b8c2fd7/CHANGELOG.md
generated: {by: "process:c8-okf-kernel-pages", at: "2026-12-24T13:00:00Z"}
verified:
  - {by: "process:c8-okf-measured-at-origin", at: "2026-12-24T14:30:00Z"}
---

# fs-kernel-object-host

## What it is

The shared host that serves every object kind a sheet describes as data. Every kind gets create, edit, delete, restore and list from here, written once, with no module code; rights stay in the shared door (`fs-kernel-rpc`), storage in the object store (`fs-kernel-objects`).

## Crate (at origin/main b8c2fd7)

`fs-object-host`:

- `HostUnit`: the unit of work of one request: the port of the shared write words (`fs-record-words`) over the object store (`write_by`); the trash is the index field `trashed`, a purge is the store's delete.
- `WordHandler`: one handler per `<kind>.<word>`, registered in `Handlers`.
- `handlers_of`: builds the handlers from the kinds the sheets name and refuses to start (a `StartProblem`) when a joined word has no word object, a rule names an unknown maker, or a command key is taken twice.
- `CheckerRegistry`: kind name to the check of its basic value.

## State

- The newest tag is `v0.5.1`. The README calls itself "a working version, only lightly tested, may change".

## Open items

The list is `CHECKLIST.md` in the repo.
