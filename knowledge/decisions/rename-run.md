---
type: Decision
title: "Rename run: a rename is a breaking release; consumers move in the same wave, no pointer crates"
description: "A rename of a published crate name happens only at a breaking version of the owning repo; every consumer switches in the same wave through the pin-round workflow; no pointer crate and no re-export of the old name is kept (CLAUDE-2-design.md section 4, rule 13)."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/data/rename-stage2-map.toml
---

# Rename run: a rename is a breaking release; consumers move in the same wave, no pointer crates

This replaces the earlier plan (one release per renamed crate, a generated pointer for the old name, consumers switch when next touched). The user and Fable decided on 23.12.2026 (CLAUDE-2-design.md section 4, rule 13, "Contract first, no shims"); `CLAUDE-2-design.md` is the rule, this page only records what it means for the run.

- **A rename of a published name** (crate, repo, contract word) happens only at a BREAKING version of the owning repo and fixes every reference in that wave. Breaking items are bundled: one breaking release per repo per wave.
- **No pointer crate, no re-export of the old path, no deprecated wrapper** ships in that release. A pointer crate is a compatibility symlink and is forbidden like one.
- **Consumers move in the SAME wave**, through the pin-round tool workflow: one commit per consumer repo. Nothing is left "to switch when touched".
- **Old pointers that already exist are not maintained**: they are deleted at the next breaking release of their repo (pointer crates right after the catch-up pin round). The registry keeps the old versions; nothing is yanked.
- **A crate or repo with no release yet** may be renamed freely before its first release. A new crate is born with its FINAL name; no rename is planned for later.
- **A gate** (fs-tool-release) lists the users of old names. A new use of an old name is red; the list may only get shorter. The retired-names count over the live locks closes the move (see the move-6 table of the strategy: repos frozen as sheet-bound modules and legacy repos are not counted).
- Work runs in batches by owner lane (batch B1 to B8 in the cut).

Sources: `ideas/CUT-rename-run-plan.md` and `ideas/CUT-rename-stage2-run.md` (internal cuts, not linked; the cuts still describe the pointer plan until they are re-cut).

Written by the bundle owner with the help of an AI assistant (Claude).
