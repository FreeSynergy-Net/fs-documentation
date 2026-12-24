---
type: Decision
title: "fs-lib-jscalendar becomes fs-format-jscalendar, one package"
description: "The JSCalendar library is renamed to the format package fs-format-jscalendar, as one package; the rename is part of the stage 2 crate rename run."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-jscalendar/blob/main/README.md
---

# fs-lib-jscalendar becomes fs-format-jscalendar, one package

- The JSCalendar library `fs-lib-jscalendar` becomes `fs-format-jscalendar`. The ruling is dated 23.12.2026.
- The ruling is ONE package, `fs-format-jscalendar`, as the format adapter. The RFC 8984 value types moved to fs-types 0.2.1, and kernel crates depend on no lib.
- It belongs to batch B8 (chain kernels) of the crate rename run. The map row is a data edit; the test data of the rename self-tests changes in the same commit.
- The rename follows the rename run: a breaking release of the owning repo, consumers move in the same wave, no pointer crate. The interfaces 0.8.0 line moves `fs-jscalendar` from 0.1 to 0.2 (in fs-events and fs-module).
- Name rule: the format family is `fs-format-*` (compare `fs-format-gltf-draco`).
- State (24.12.2026, checked against the org repo list and the repo at origin/main): the rename has NOT happened yet; the repo is still `fs-lib-jscalendar`, version 0.2.1, newest tag `v0.2.1`, and no repo `fs-format-jscalendar` exists.

Sources: `ideas/CUT-rename-run-plan.md` (batch B8) and `ideas/CUT-format-directory.md` (internal cuts, not linked).

Written by the bundle owner with the help of an AI assistant (Claude).
