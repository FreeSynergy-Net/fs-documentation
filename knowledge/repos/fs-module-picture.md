---
type: Repo
title: "fs-module-picture"
description: "Module picture: still pictures as Photograph and Painting with image records; main holds only the licence files, the interface slice is on a branch."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-picture
tags: [picture, module, media]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-picture/tree/main
  - resource: https://github.com/FreeSynergy-Net/fs-module-picture/blob/unreviewed/pi1a-init/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-picture/blob/unreviewed/pi1a-init/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-picture/blob/unreviewed/pi1a-init/CHANGELOG.md
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
---

# fs-module-picture

## What it is

On `main` the repo holds only `LICENSE-APACHE` and `LICENSE-MIT` (head 9803eca). Everything else is on the branch `unreviewed/pi1a-init` (head becba199, slice PI-1a, nothing released).

The module `picture`: what a person made or keeps as a still picture. It holds the works (`Photograph`, `Painting`, both schema.org kinds extending `CreativeWork`) and their image records (`ImageObject`, tied to the work by a `Depiction` of the medium `picture-2d`). A work holds only the NAME of its image record, never bytes or a path. It does not hold the bytes (storage), editing steps, capture, galleries or licence maths.

On the branch (one crate `fs-picture-module`, all bodies `todo!()` for the trait review): the names, `Picture`, `PictureKind`, `ImageRecord`, `Licence` with the null object `NoLicenceGiven` (a missing licence is recorded as such, never a default open licence), the seam `StatByRef` (a temporary private mirror of a method the storage contract is to get) and the port `Pictures`.

## Contents

On `main`:

- `LICENSE-APACHE`
- `LICENSE-MIT`

On the branch `unreviewed/pi1a-init` the crate, a checklist, a changelog, a README and CI callers were added (the file list was not read in full).

## Licence

MIT OR Apache-2.0 (README of the branch); the two licence files are on `main`.

## State

- Version: not stated on `main`; the branch is "Unreleased".
- Default branch: `main`. Last push: 2026-12-15T02:56:51Z.
- The `[patch]` block of the branch is development only and goes before any tag.

## Open items

Unchecked lines of `CHECKLIST.md` on the branch, first ones verbatim:

- [ ] PI-1a: the interface commit (traits and types, `todo!()` bodies) is reviewed by an Opus trait review before any body is written.
- [ ] PI-1b: bodies, texts and the kit.
- [ ] PI-1c: the store on fs-objects 0.3 and the catalog (picture.create/get/list/update, image.attach; no delete in slice 1). Full review before a tag.
- [ ] The module `files` lacks two commands: store bytes and return a reference, and the facts of a stored file (cards are filed at [fs-module-files](fs-module-files.md)).
- [ ] The `FileRef` carries a SHA-256, the files backend hashes with blake3: resolve before the store of PI-1c.
- [ ] Privacy at galleries and export: strip or ask before EXIF and XMP metadata (location, device, time) leave the person's own store; there is no stripping in our repos yet.
