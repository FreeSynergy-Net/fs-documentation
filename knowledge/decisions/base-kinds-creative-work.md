---
type: Decision
title: "Base kinds CreativeWork, Document and Page"
description: "fs-kernel-types has the base kinds CreativeWork, Document (extends CreativeWork) and Page (extends Document), and a checked basic type mediaType; no tag yet."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/crates/fs-types/src/kit/creative_work.rs
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/crates/fs-types/src/media_type_name.rs
---

# Base kinds CreativeWork, Document and Page

- `CreativeWork` extends `Object` (name, description, date published, language, licence).
- `Document` extends `CreativeWork` and adds `content` and a required `mediaType`; `Page` extends `Document`.
- `mediaType` is a checked basic type (media type syntax, RFC 6838), default `text/markdown` for documents.
- Landed on `main` of `fs-kernel-types` on 14.12.2026 together with a quantity word `measure` with a `dimension`; not tagged yet (the next version is 0.1.12).
- Documents, tables and drawings build on these kinds.
