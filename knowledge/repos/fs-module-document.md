---
type: Repo
title: "fs-module-document"
description: "Module document: documents and pages as AS2 objects; module, store and service crates on main, v0.0.1 released."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-document
tags: [document, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-document/blob/dbdbc709/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-document/blob/dbdbc709/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-document/blob/dbdbc709/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-document/blob/dbdbc709/CHANGELOG.md
generated: {by: "process:okf-round13", at: "2026-12-16T16:18:47Z"}
---

# fs-module-document

## What it is

The module `document`: documents as AS2 `Document` (a `CreativeWork` with `content` and a required `mediaType`), the data side of the program [fs-writers](fs-writers.md). On `main` (head dbdbc709)") three crates: `fs-document-module` (the keys of `document.list`, `.get`, `.create`, `.edit`, the text rules, the port `Documents` with a memory store; an edit names the revision it was read at; no delete), `fs-document-store` and `fs-document-service`.

## Contents

At the head of `main`: `.cargo/`, `.config/`, `.github/`, `catalog/`, `crates/` (the three crates above), `texts/`, `CHANGELOG.md`, `CHECKLIST.md`, `README.md` (still says slices D1a and D1b-1, out of date against the crates), `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `LICENSE-APACHE`, `LICENSE-MIT`.

## Licence

MIT OR Apache-2.0 (`Cargo.toml`); both licence files at the top level.

## State

- `v0.0.1` tagged at `main` dbdbc709 and released by CI (rpm and msi, pre-release). Not yet checked here: whether it is in the package channel.
- Working version, only lightly tested.

## Open items

The list is `CHECKLIST.md` on `main` (dbdbc709); not copied here.
