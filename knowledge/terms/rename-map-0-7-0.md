---
type: Term
title: Rename map 0.7.0 (crate names)
description: Old crate name to new crate name for the 0.6.x to 0.7.0 contract line, as read from origin. Covers crate names only; type, trait and command renames are described in prose in the 0.7.0 changelog section.
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/data/rename-stage2-map.toml
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/next/0.7.0/CHANGELOG.md
generated:
  by: "process:okf-seed-interim"
  at: "2026-12-14T17:57:23Z"
---

# Rename map 0.7.0 (crate names)

Source of the table: `data/rename-stage2-map.toml` in `fs-tool-release` (origin, branch `main`). It holds 96 `[[pair]]` rows. One row is marked `manual` and is not part of the table, so 95 rows qualify. The table below shows the first 40 of them, in the file's own order (step 0 first). The `where` column is the repo that holds the new crate.

The file covers crate names only. Renames of types, traits and commands (for example `module::Verdict` becoming `Ruling<Allowed, Denied>`, and the new `CommandKey`, `KindName`, `KindKey`) are not in the map. They are described in prose in the `0.7.0` section of the changelog (`CHANGELOG.md`, linked above).

| old | new | where |
|---|---|---|
| fs-types | fs-kernel-types | fs-kernel-types |
| fs-records | fs-kernel-types-records | fs-kernel-types |
| fs-conformance | fs-kernel-types-conformance | fs-kernel-types |
| repo-gates | fs-kernel-types-repo-gates | fs-kernel-types |
| regenerate | fs-kernel-types-regenerate | fs-kernel-types |
| fs-ballot | fs-lib-ballot | fs-lib-ballot |
| fs-ballot-testdata | fs-lib-ballot-testdata | fs-lib-ballot |
| fs-tally | fs-lib-tally | fs-lib-tally |
| fs-document | fs-lib-document | fs-lib-document |
| fs-document-html | fs-lib-document-html | fs-lib-document |
| fs-site | fs-lib-document-site | fs-lib-document |
| fs-access | fs-module-access | fs-module-access |
| fs-package | fs-module-packages | fs-module-packages |
| fs-objects | fs-kernel-objects | fs-kernel-objects |
| fs-object-model | fs-kernel-object-model | fs-kernel-objects |
| fs-jscalendar | fs-lib-jscalendar | fs-lib-jscalendar |
| fs-interfaces | fs-kernel-interfaces | fs-kernel-interfaces |
| fs-events | fs-kernel-events | fs-kernel-interfaces |
| fs-storage | fs-kernel-storage | fs-kernel-interfaces |
| fs-mcp | fs-kernel-mcp | fs-kernel-interfaces |
| fs-person-directory | fs-kernel-person-directory | fs-kernel-interfaces |
| fs-group-directory | fs-kernel-group-directory | fs-kernel-interfaces |
| fs-agreement-directory | fs-kernel-agreement-directory | fs-kernel-interfaces |
| fs-proposal-directory | fs-kernel-proposal-directory | fs-kernel-interfaces |
| fs-module | fs-kernel-module | fs-kernel-interfaces |
| fs-components-app | fs-kernel-components-app | fs-kernel-components |
| fs-components-calendar-grid | fs-kernel-components-calendar-grid | fs-kernel-components |
| fs-components-catalog | fs-kernel-components-catalog | fs-kernel-components |
| fs-components-charts | fs-kernel-components-charts | fs-kernel-components |
| fs-components-commands | fs-kernel-components-commands | fs-kernel-components |
| fs-components-core | fs-kernel-components-core | fs-kernel-components |
| fs-components-editor | fs-kernel-components-editor | fs-kernel-components |
| fs-components-fields | fs-kernel-components-fields | fs-kernel-components |
| fs-components-filepicker | fs-kernel-components-filepicker | fs-kernel-components |
| fs-components-form | fs-kernel-components-form | fs-kernel-components |
| fs-components-kanban | fs-kernel-components-kanban | fs-kernel-components |
| fs-components-lists | fs-kernel-components-lists | fs-kernel-components |
| fs-components-map | fs-kernel-components-map | fs-kernel-components |
| fs-components-map-fuzz | fs-kernel-components-map-fuzz | fs-kernel-components |
| fs-components-measures | fs-kernel-components-measures | fs-kernel-components |

Rows left out of this table: 55 more qualifying rows. Read the rest in the source file linked in `sources`.
