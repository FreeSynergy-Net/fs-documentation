---
type: Repo
title: "fs-lib-storage-local"
description: "Local-folder provider of the storage contract: real files in one folder; v0.2.0 served, it fixes a data loss in the trash of 0.1.0."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-storage-local
tags: [storage, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-storage-local/blob/7d2fcdbd/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-storage-local/blob/7d2fcdbd/CHANGELOG.md
generated: {by: "process:okf-round14", at: "2026-12-16T16:27:44Z"}
---

# fs-lib-storage-local

## What it is

The local-folder provider of the storage contract (`StorageProvider` of `fs-kernel-storage`): the real files of one folder under their real names, with a trash. The files module sits on it. Every disk access is confined to the root.

## Licence

MIT OR Apache-2.0.

## State

- `v0.2.0` tagged and served (reported by its owner, 2026-12-16); working version.
- Do not use `0.1.0`: with a missing or broken index, moving a file to the trash could overwrite an earlier trashed file. 0.2.0 fixes this and refuses to open an index it cannot read.
- The README still says "Not released" (out of date).

## Open items

The list is `CHECKLIST.md` in the repo.
