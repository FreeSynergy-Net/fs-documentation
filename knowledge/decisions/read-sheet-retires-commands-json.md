---
type: Decision
title: "read_sheet accepted: commands.json is to be retired"
description: "One parser of the module sheet (commands.toml) in fs-kernel-module replaces the generated, committed commands.json; nothing starts before object-layer step 1 has landed."
status: draft
x-decided: 2026-12-21
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/CHANGELOG.md
---

# read_sheet accepted: commands.json is to be retired

- The cut `CUT-read-sheet` (in the strategy's ideas folder, not public) is accepted by both advisors. Target: one `read_sheet` in fs-kernel-module; `fs-blueprint commands --check` means "the sheet reads clean"; services embed the sheet; no generated JSON is committed. The sheet stays TOML.
- Order: nothing starts before object-layer step 1 has landed; until then a new sheet key is added in all three places (sheet words, JSON writer, JSON reader).
- Landed on fs-tool-release `main` (21.12.2026): the sheet key `dimension` (a measure field) and the sheet key `old_keys` (per kind, deprecated command keys, checked for shape and duplicates). The remaining checks for `old_keys` are open cards in the CHECKLIST.

Written by the bundle owner (C6 worker) on 21.12.2026 from the cut and the checklist named in the sources; Written with the help of an AI assistant (Claude).
