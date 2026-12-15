---
type: Repo
title: "fs-module-files"
description: "Module files: folders, rename, trash and restore through a storage provider; first slice on main, with cards for the commands the media modules need."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-files
tags: [files, module]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-files/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-files/blob/main/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-files/blob/main/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
---

# fs-module-files

## What it is

The service of the files program: it serves the folders and files of a real local folder to the forms host as the form `rows@1.0.0` and takes the commands to list, look up, make a folder, rename, move, trash, restore and delete for good (`files.list`, `files.get`, `files.folder.create`, `files.rename`, `files.move`, `files.trash`, `files.restore`, `files.delete`). Writes are for people only. Two crates: `fs-files` (the logic over the storage provider trait) and `fs-files-service` (the door and the binary). Per the README it needs the module `person` for the owner and does not start without it. Not in slice 1: upload, search, S3, sharing, previews, versions.

An earlier version of this page said the code was on a branch only; since then the first slice is on `main` (head 040646b3).

## Contents

On `main`:

- `.cargo/`, `.github/`, `.fs-rules.toml`, `.gitattributes`, `.gitignore`
- `CHANGELOG.md`, `CHECKLIST.md`, `DESIGN.md`, `README.md`
- `Cargo.toml`, `Cargo.lock`, `clippy.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`
- `catalog/`, `crates/` (`fs-files`, `fs-files-service`), `metainfo.xml`, `texts/`

## Licence

MIT OR Apache-2.0 (`Cargo.toml`); both licence files at the top level.

## State

- Version: 0.0.1, "working version, only lightly tested, may change"; not released.
- Default branch: `main`. Last push: 2026-12-15T03:02:43Z.
- The workspace uses a development-only `[patch]` block until the storage contract crate and the local storage provider are released (checklist, first block).

## Open items

New cards on `main` (15.12.2026), verbatim:

- [ ] 15.12. The picture, sound and capture modules need two commands of this module (module lacks command): a way to store bytes and get back a `FileRef`, and a way to read the FACTS of a stored file (media type, size, and for an image width and height) under the caller's rights; a foreign or missing file answers NotFound alike. Until then the picture module asks a port with a fake.
- [ ] 15.12. Hash: `FileRef` of the object model names SHA-256, this module hashes with blake3: settle which one is the identity of a file (one answer, in the contract) before the media modules attach files.
- [ ] 15.12. After the common connection base (cooperation-platforms plan, revision 9): a platform as a storage PLACE: a new storage provider kind per platform that can store (Telegram saved messages/channel, Matrix media, mail attachments); `files` shows it like any other place, marked "robust, not secret".

The picture module that waits for the two commands is [fs-module-picture](fs-module-picture.md). Other lines: release of the storage contract and local provider, sorting by type, settings for the root folder, search, rights beyond the owner, Windows tried only in CI; see the file.
