---
type: Repo
title: "fs-module-board"
description: "Module board: stored arrangement of objects in columns and lanes, plus placement kinds (column-rank, free) on unmerged branches; working version, not released."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-board
tags: [board, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/blob/main/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/blob/unreviewed/wb2-placement/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/blob/unreviewed/wb2-placement/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/tree/unreviewed/wb2-placement/crates
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/blob/unreviewed/wb2b-read-scope/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/blob/unreviewed/wb2b-read-scope/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-board/tree/unreviewed/wb2b-read-scope/crates
generated: {by: "process:okf-seed-interim", at: "2026-12-14T20:48:31Z"}
---

# fs-module-board

## What it is

The board module: a stored arrangement of objects of any kind in columns and lanes; a board holds references, never the objects. Per the README it is a working version, not for end users: the crate `fs-module-board` holds the model, the hand order and the repository over `fs-objects`, and `fs-module-board-service` serves the contract `board.capnp` and the form `cards-in-columns`. Cards of the kind `Task` are read from the planning module.

Placement (on the branches below, not landed): where the cards of a board stand is the trait `Placement` (`model::placement`, one table `KINDS`) with two kinds, `ColumnRank` (the default: a column and a rank key per card) and `Free` (cards at free places on a canvas, written one card at a time by `place.set`). Connectors (`connector.add`, `connector.edit`, `connector.remove`) are arrows between two cards with a label and a style name, on a board of any kind.

## Contents

From `main` (read in an earlier round):

- `.cargo/`
- `.fs-rules.toml`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `Cargo.lock`
- `Cargo.toml`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `catalog/`
- `clippy.toml`
- `commands.toml`
- `crates/`
- `metainfo.xml`
- `texts/`

## Placement kinds (branches, not landed)

- Branch `unreviewed/wb2-placement` (head 4bc3004 as named in the round order; not re-checked): `Placement` trait in `crates/fs-module-board/src/model/placement.rs`; kinds `column_rank.rs` and `free.rs`; connectors in `model/connector.rs` and `model/connector_ops.rs`; commands `commands_place.rs` and `commands_connector.rs` in the service crate.
- Branch `unreviewed/wb2b-read-scope` (head 9840c24 as named in the round order; not re-checked): the same files plus `crates/fs-module-board-service/src/placement_rows.rs` and the test `tests/placement_read.rs`, which add the read scopes `places:<board>` and `connectors:<board>` (`rows@1.0.0`).
- The README on both branches: `place.set` writes one card (`x`, `y`, `width`, `height`, `front`); a free board refuses `card.move` and `lane.*` with a typed reason; `place.set` on a column board is refused (`wrong-kind-for-this-board`).

## Licence

`LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. The README and `Cargo.toml` (`license = "MIT OR Apache-2.0"`) state MIT OR Apache-2.0. GitHub's detector reports Apache-2.0 only.

## State

- Version: 0.1.0 (`Cargo.toml` workspace on `main`, as read in an earlier round; not re-read now).
- Default branch: `main`.
- Last push: 2026-12-14T20:44:10Z (repository `pushedAt`, covers all branches).
- Nothing is released; the README says the MSI is not proven for this module.

## Open items

Unchecked lines of `CHECKLIST.md` on branch `unreviewed/wb2b-read-scope` (the later of the two branches; the list on `wb2-placement` is older), verbatim, with internal role names replaced by `[role]`. The `main` branch was not re-listed for a checklist in this round:

- [ ] A conversion command between placement kinds (the kind of a board that holds cards is fixed today, `placement-kind-fixed`).
- [ ] Form `cards-on-canvas` (the canvas component is built by [role]): shows the `free` places and the connectors; not in this repo yet.
- [ ] The hard-coded level set (`OWNER`, `OWNER_BOT`, `STRANGER`) in `crates/fs-module-board-service/src/rules.rs` against profiles (`CLAUDE-2-design.md` section 3, rule 11): the rights come from a permit profile of the settings module.
- [ ] `card.move` becomes an alias of `place.set` (card) for the kind `column-rank` later.
- [ ] A person-level list of the cards that are on a board for anybody (to tell "hidden" from "gone" exactly): until then an unplaced card the asker does not see reads as gone, without an id.
- [ ] The contract `board.capnp` (repo fs-kernel-interfaces, `schema/board.capnp`, additive step there, not here): `struct Board` needs `placement @6 :Text`, `free @7 :List(FreePlace)` (card id, x, y, width, height as decimal text, z as rank text) and `connectors @8 :List(Connector)` (id, from, to, label, style); `Boards::editColumns` and `moveCard` are the calls the new commands are declared against.
- [ ] Geometry (`Point`, `Extent`) is a local copy; it moves to fs-types ([role], post-0.7.0), then this copy is deleted.
