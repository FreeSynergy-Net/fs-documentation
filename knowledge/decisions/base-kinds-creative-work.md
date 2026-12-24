---
type: Decision
title: "Base kinds CreativeWork, Document and Page"
description: "fs-kernel-types has the base kinds CreativeWork, Document (extends CreativeWork) and Page (extends Document), and a checked basic type mediaType; released (first tag v0.1.12)."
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
- Landed on `main` of `fs-kernel-types` on 14.12.2026 together with a quantity word `measure` with a `dimension`. State (24.12.2026, checked at origin/main b4be976): the changelog entry that adds the base kinds is the 0.1.12 entry (package MV-2: `CreativeWork`, `Document`, `Page`); the tag `v0.1.12` is the first release with them (also in every later tag up to the current `v0.2.6`); `derived_kinds.rs` resolves `CreativeWork`, `Document` and `Page`.
- Documents, tables and drawings build on these kinds.
