---
type: Repo
title: "fs-module-picture"
description: "Module picture: still pictures as Photograph and Painting with image records; slices PI-1a to PI-1d and tag prep on main, no tag; tag gate K1 is on an unlanded branch."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-picture
tags: [picture, module, media]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-picture/blob/6281f10a/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-picture/blob/6281f10a/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-picture/blob/6281f10a/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-picture/blob/6281f10a/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-picture/tree/unreviewed/k1-unavailable
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-module-picture

## What it is

The module `picture`: what a person made or keeps as a still picture. It holds the works (`Photograph`, `Painting`, both schema.org kinds extending `CreativeWork`) and their image records (`ImageObject`, tied to the work by a `Depiction` of the medium `picture-2d`). A work holds only the NAME of its image record, never bytes or a path. It does not hold the bytes (storage), editing steps, capture, galleries or licence maths.

Landed on `main` (head 6281f10a), three crates:

- `fs-picture-module` (PI-1a, PI-1b): the names, `Picture`, `PictureKind`, `ImageRecord`, the licence by name with the null object `NoLicenseGiven` (a missing licence is recorded as such, never a default open licence), the seam `StatByRef` (a temporary private mirror of a method the storage contract is to get), the port `Pictures`, the texts (en, de) and the conformance kit with hostile rows.
- `fs-picture-store` (PI-1c): the port over `fs-objects` (a work is an AS2 object of the context `picture` with an inline `ImageObject`; own works only; a foreign and a missing work answer alike; codes only), the catalog (`picture.list/get/create/update`, `image.attach/remove`, no delete) and the store kit.
- `fs-picture-service` (PI-1d): the module as a service behind the door, owner only, forms `rows` and `single-record`.

## Contents

At the head of `main`: `.cargo/`, `.config/`, `.github/`, `catalog/`, `crates/` (the three crates above), `texts/`, `CHANGELOG.md`, `CHECKLIST.md`, `README.md`, `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `LICENSE-APACHE`, `LICENSE-MIT`.

## Licence

MIT OR Apache-2.0 (README); the two licence files are at the top level. GitHub's detector reports Apache-2.0 only.

## State

- Version 0.0.1 (changelog heading "0.0.1 - 15.12.2026", working version, only lightly tested, may change), NO tag. `main` is 6281f10a, "Tag prep 0.0.1": the development `[patch]` is dropped (registry pins for rpc, rights, service-shell 0.7.0 and interfaces 0.7.1), `rust-version` 1.95 (verified on origin, 2026-12-15). Last push: 2026-12-15T18:47:31Z.
- Tag gate K1 is still open on `main`: the CHANGELOG says so. The fix is on the branch `unreviewed/k1-unavailable` (head 2cc4da92, "K1: StatByRef gets a second outcome Unavailable; unreachable files are never 'not there'"), NOT landed (it is not an ancestor of `main`).
- The files seam is still `FilesNotConnected` on `main`: `image.attach` answers unknown-record until a real adapter exists, because `fs-kernel-storage` cannot look a file up by its reference yet.
- A full review (own pictures only, no existence oracle, no path in an error) is due before a tag.

## Open items

Unchecked lines of `CHECKLIST.md` at 6281f10a (the K1 line is closed on the branch only); the first ones verbatim:

- [ ] PI-1a: the interface commit (traits and types, `todo!()` bodies) is reviewed by an Opus trait review before any body is written.
- [ ] The real files seam: `fs-kernel-storage` has `stat(&EntryId)` only and a `FileRef` is content addressed, so no adapter over released `StorageProvider` can answer `stat_by_ref` today.
- [ ] TAG GATE K1 (advisor, PI-1d): no picture tag before either the real files adapter is in, or `StatByRef` gets a second outcome `Unavailable`.
- [ ] The module `files` lacks two commands: store bytes and return a reference, and the facts of a stored file (cards are filed at [fs-module-files](fs-module-files.md)).
- [ ] The `FileRef` carries a SHA-256, the files backend hashes with blake3.
- [ ] Privacy at galleries and export: strip or ask before EXIF and XMP metadata (location, device, time) leave the person's own store; there is no stripping in our repos yet.

More lines (advisor findings N1 to N4: a files failure reads as an unknown object, one bad record fails a whole `list` page, an owner query in `fs-objects`, a key cursor once delete exists; the owner always from the caller's context, never from the storage facts) are in the file.
