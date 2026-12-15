---
type: Repo
title: "fs-module-document"
description: "Module document: documents and pages as AS2 objects; module, store and service crates on main, no tag; the tag-prep branch (changelog heading) is not landed."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-document
tags: [document, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-document/blob/b4efdcbd/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-document/blob/b4efdcbd/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-document/blob/b4efdcbd/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-document/blob/011227d3/CHANGELOG.md
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-module-document

## What it is

The module `document`: documents as AS2 `Document` (a `CreativeWork` with `content` and a required `mediaType`), the data side of the program [fs-writers](fs-writers.md). On `main` (head b4efdcbd, "Drop the person DEV patch: fs-person 0.7.0 from the registry (pin-only)") three crates: `fs-document-module` (the keys of `document.list`, `.get`, `.create`, `.edit`, the text rules, the port `Documents` with a memory store; an edit names the revision it was read at; no delete), `fs-document-store` and `fs-document-service`.

## Contents

At the head of `main`: `.cargo/`, `.config/`, `.github/`, `catalog/`, `crates/` (the three crates above), `texts/`, `CHANGELOG.md`, `CHECKLIST.md`, `README.md` (still says slices D1a and D1b-1, out of date against the crates), `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `LICENSE-APACHE`, `LICENSE-MIT`.

## Licence

MIT OR Apache-2.0 (`Cargo.toml`); both licence files at the top level.

## State

- No tag. `main` CHANGELOG still says "Unreleased". `rust-version` 1.95; no `[patch]` block on `main` (verified on origin, 2026-12-15). Last push: 2026-12-15T18:35:33Z.
- The branch `unreviewed/tag-prep` (head 011227d3, "Tag prep 0.0.1: changelog heading with the working-version note, V1 review card") is NOT landed (not an ancestor of `main`).

## Open items

`CHECKLIST.md` on `main` (b4efdcbd) holds 13 unchecked lines (not copied), among them: delete and restore (the advisors differ in one line), D1c packaging (`catalog/types.bin`, `metainfo.xml`, release workflow), versions and trash as generic handlers, the settings profile for the media types and the length limit, and the page (wiki) kind with parent and order.
