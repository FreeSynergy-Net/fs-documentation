---
type: Term
title: "Rename wave (crate names)"
description: "The two stages of the name wave: repository names first (done), crate names second; a rename of a published name happens only at a breaking version and every consumer moves in the same wave, with no pointer crate."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/data/rename-stage2-map.toml
---

# Rename wave (crate names)

- **Stage 1, repository names:** done. Repositories carry the family words (`fs-kernel-*`, `fs-lib-*`, `fs-module-*`, `fs-tool-*`, program names without a prefix word).
- **Stage 2, crate names:** the crates follow the family words, for example `fs-types` becomes `fs-kernel-types` and `fs-interfaces` becomes `fs-kernel-interfaces`. The pairs are listed in [Rename map 0.7.0](rename-map-0-7-0.md).
- **No pointer crates (CLAUDE-2-design.md section 4, rule 13, 23.12.2026):** a published name is renamed only at a BREAKING version of the owning repo; the old name is not kept as a pointer or re-export, and every consumer moves in the same wave through the pin-round workflow. Crates that were never published are renamed in place. Existing pointers are deleted at the next breaking release of their repo. See [Rename run](../decisions/rename-run.md).
- **Rules of the run:** binaries keep their names; history (changelogs, released docs) is never rewritten; the list of old users may only get shorter.
- **New code** uses the new names at once; a module written before the wave lists every crate by new and old name in its change report.

Written by the bundle owner with the help of an AI assistant (Claude); the cut is an internal working note.

## German scratch file names renamed (round 15)

- The German names of the session working notes (the strategy start file and its handoff files) are renamed to English names when a session touches them; the old name is gone and no symlink stays. The strategy start file and the handoff are named in CLAUDE.md.
- Working notes that are still German are renamed the same way when they are touched, not in a sweep.
- The rename rule of the bundle (no symlinks, references fixed in the same go) applies to each file when it is touched.

Written by the bundle owner with the help of an AI assistant (Claude).
