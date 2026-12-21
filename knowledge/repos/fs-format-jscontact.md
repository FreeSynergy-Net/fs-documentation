---
type: Repo
title: "fs-format-jscontact"
description: "Format package: import and export of contacts between JSContact (RFC 9553) / vCard and the profile objects; idea stage, no code yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-format-jscontact
tags: [format, contacts, object-layer]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-format-jscontact/blob/f9b127b/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-format-jscontact/blob/f9b127b/CHECKLIST.md
generated: {by: "process:c2-manual", at: "2026-12-21T00:00:00Z"}
---

# fs-format-jscontact

## What it is

A format package of the format directory: it reads and writes contacts as JSContact (RFC 9553) and vCard and maps them to and from the profile fields of the person module. The standard's file is only the edge (import / export); the store holds the profile fields (joint advisor answer 21.12.2026, step 1f of the object layer). The typed model comes from `fs-lib-jscontact`; vCard is meant to go through an existing crate.

## State

Created 21.12.2026, empty of code; the open items are in its `CHECKLIST.md`. It waits for steps 1a, 1b and 1e of the object layer.

## Related

- [fs-module-person](fs-module-person.md): its profile kind sheet (order 1f) replaces `profile_patch.rs` with this package.
