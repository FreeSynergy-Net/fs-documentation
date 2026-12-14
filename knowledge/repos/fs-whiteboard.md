---
type: Repo
title: "fs-whiteboard"
description: "Program whiteboard: cards at free places on a canvas, joined by arrows; description only, on an unmerged branch, canvas component not built."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-whiteboard
tags: [whiteboard, program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-whiteboard/blob/unreviewed/wb4-whiteboard-description/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-whiteboard/blob/unreviewed/wb4-whiteboard-description/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-whiteboard/blob/unreviewed/wb4-whiteboard-description/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-whiteboard/tree/unreviewed/wb4-whiteboard-description/forms
  - resource: https://github.com/FreeSynergy-Net/fs-whiteboard/tree/unreviewed/wb4-whiteboard-description
generated: {by: "process:okf-seed-interim", at: "2026-12-14T20:48:31Z"}
---

# fs-whiteboard

## What it is

A description package: no program code. A whiteboard is a board whose cards sit at free places on a canvas. The arrangement is served by the module `board` (repo `fs-module-board`: placement kind `free`, command `place.set`, connectors), the vector content by the module `drawing` (repo `fs-module-drawing`), and the canvas by the component `canvas` (`fs-components-canvas`, not built yet). The form `forms/W1-cards-on-canvas.toml` is slice W1: one board, drag a card, draw arrows between cards, place a Drawing card by reference. The drawing editor is the separate program `fs-draw`.

## Contents

Read from the branch `unreviewed/wb4-whiteboard-description`:

- `.fs-rules.toml`
- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `CHECKLIST.md`
- `CLAUDE.md`
- `DESIGN.md`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `catalog/`
- `data/` (interim sample board, 6 cards and 2 connectors)
- `forms/` (`W1-cards-on-canvas.toml`)
- `scaffold.toml`
- `texts/`

## Branch state

- This page is read only from the branch `unreviewed/wb4-whiteboard-description`, head 0564f7a (committed 2026-12-14T20:45:51Z). The files are NOT on `main`.
- GitHub reports this branch as the repository's default branch. The `main` branch was not read for this page.
- The README says: working version, only lightly tested, may change. Nothing is visible yet: the canvas component does not exist and the form `cards-on-canvas` is not in the board catalog.

## Licence

`LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. The README says "Dual licensed `MIT OR Apache-2.0`". GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (`[program] version` in `scaffold.toml`; no `Cargo.toml`).
- Slice W1: descriptions and texts only; not run against the host; not released (no tag).
- Last push: 2026-12-14T20:45:52Z (repository `pushedAt`).

## Open items

Unchecked lines of `CHECKLIST.md` on branch `unreviewed/wb4-whiteboard-description`, verbatim (internal role names replaced by `[role]`):

- [ ] Component `fs-components-canvas` (pan, zoom, children at positions; events CardPlaced, ConnectorAdded, ConnectorEdited, ConnectorRemoveRequested): not built yet, no rev; then name its rev in scaffold.toml (owner: [role], components)
- [ ] Forms/block catalog: register block `canvas`, triggers `card-placed` -> `place.set`, `connector-added` -> `connector.add`, `connector-edited` -> `connector.edit`, `connector-remove-requested` -> `connector.remove`; check W1 and run `fs-starter --sample-data --picture` (owner: [role], forms)
- [ ] Form `cards-on-canvas@1.0.0` over the read scopes `places:<board>` and `connectors:<board>` in the board catalog; needs the capnp/read scopes (owner: [role])
- [ ] `board.capnp`: additive step for placement `free`, places and connectors (owner: [role], contracts)
- [ ] fs-blueprint catalog knows the board capabilities `place.set`, `connector.add`, `connector.edit`, `connector.remove` and the module `drawing`; capability `whiteboards` in `schema/capabilities.txt` (owner: [role])
- [ ] Sample data: the module board ships a free-placement sample (6 cards, 2 connectors); then remove `data/sample-board.toml` and point to it (owner: board module)
- [ ] Modules merged to main: fs-module-board (now branch unreviewed/wb2b-read-scope, head 9840c24) and fs-module-drawing (now branch unreviewed/d1-drawing-kind, head b03a095); then pin their tags in scaffold.toml
- [ ] The program opens as the command `fs-whiteboard`: the starter must start `fs-forms-run` with this blueprint (owner: forms)
- [ ] W2: a Drawing card shows a thumbnail on the canvas and opens `fs-draw` (needs drawing thumbnails and the canvas)
- [ ] Windows: the release caller builds the x86_64 MSI (data kind); confirm the smoke test starts it there
- [ ] Add `[contract]` and `[ci]` blocks of scaffold.toml once the module contracts have ids and the CI pin is chosen
