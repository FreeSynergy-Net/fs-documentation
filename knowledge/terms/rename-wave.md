---
type: Term
title: "Rename wave (crate names)"
description: "The two stages of the name wave: repository names first (done), crate names second (run for the 0.7.0 line); old names stay as thin pointer crates until every user has switched."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/data/rename-stage2-map.toml
---

# Rename wave (crate names)

- **Stage 1, repository names:** done. Repositories carry the family words (`fs-kernel-*`, `fs-lib-*`, `fs-module-*`, `fs-tool-*`, program names without a prefix word).
- **Stage 2, crate names:** the crates follow the family words, for example `fs-types` becomes `fs-kernel-types` and `fs-interfaces` becomes `fs-kernel-interfaces`. The pairs are listed in [Rename map 0.7.0](rename-map-0-7-0.md).
- **Old names keep working** until every user has switched: a published old name gets one more patch version that is a generated pointer crate to the new name, so one type identity exists. Crates that were never published are renamed in place.
- **Rules of the run:** binaries keep their names; history (changelogs, released docs) is never rewritten; the list of old users may only get shorter.
- **New code** uses the new names at once; a module written before the wave lists every crate by new and old name in its change report.

Written by the bundle owner with the help of an AI assistant (Claude); the cut is an internal working note.

## German scratch file names renamed (round 15)

- `STRATEGIE-START.md` is now `STRATEGY-START.md` in `.scratch`: the old name is no longer there. The strategy handoff is `HANDOFF-strategy-current.md`, with `HANDOFF-strategy-history-*.md` files beside it.
- Still German in `.scratch` and not renamed in this round: `UEBERGABE-koordinator-aktuell.md`, `UEBERGABE-strategie-2026-11-23.md`, `ABSCHLUSS-strategie-2026-11-20.md`, `AUFRAEUMEN-offen.md`, and the `BERICHT-*` files.
- The rename rule of the bundle (no symlinks, references fixed in the same go) applies to each file when it is touched.

Written by the bundle owner with the help of an AI assistant (Claude).
