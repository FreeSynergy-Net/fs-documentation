---
type: Repo
title: "fs-lib-appstream"
description: "Reads AppStream metainfo and catalog XML into typed data behind the port Metainfo (roxmltree adapter)."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-appstream
tags: [lib, appstream]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-appstream/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-appstream/blob/main/CHECKLIST.md
generated: {by: "claude-sonnet-5-5 (repo page writer), read from origin", at: "2026-12-21T12:00:00Z"}
---

# fs-lib-appstream

## What it is

Pattern Adapter (port `Metainfo`, reader `RoxmltreeMetainfo`). Reads a collection or a single component: ids, texts in languages, urls, icons, screenshots, releases with artifacts, relations, `<custom>` values, developer, categories, keywords, and our `fs-*` attributes. Not a writer, not a package model; checksums are read, never verified. The crate `appstream` was checked first and fails on our real catalog (see the README).

## State

- main f4667057 (21.12.2026), tag v0.1.1, release run green.
- Licence: MIT OR Apache-2.0.

## Open items

See `CHECKLIST.md` of the repo (read from origin, never copied here).
