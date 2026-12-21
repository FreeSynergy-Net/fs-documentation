---
type: Repo
title: "fs-kernel-forms"
description: "FreeSynergy Forms: declarative frontend descriptions and the runner that turns them into windows, plus the survey and poll engine; 0.11.0 is tagged, no forms crate is in the registry (Blinc boundary)."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-kernel-forms
tags: [forms, kernel, frontend]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/ccb39704/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/ccb39704/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/ccb39704/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/ccb39704/Cargo.toml
generated: {by: "process:okf-round15", at: "2026-12-16T17:07:05Z"}
---

# fs-kernel-forms

## What it is

Declarative frontend descriptions (forms) and the runner that turns them into windows, plus the survey and poll engine (answers can be named or anonymous). The repository is a library workspace; the one executable host is [fs-starter](fs-kernel-starter.md), which calls `fs-forms-run`. Crates (`crates/`): `fs-forms-core`, `-layout`, `-exchange`, `-store`, `-bind`, `-client`, `-server`, `-run`, `-simple`, `-testdata`, `-bin`, `fs-layouts-rpc`.

## Licence

Apache-2.0 per GitHub metadata; `LICENSE-APACHE` and `LICENSE-MIT` at the top level.

## State

- Tag `v0.11.0` (commit ccb39704, 2026-12-16): fs-components 0.10.0, the module form Edit page (first start), shower template 1.1.0 (an action on the empty page), vault words refused at load (reported by the owner). Working version, only lightly tested, may change.
- No forms crate is in the registry: every crate is `publish = false`. Consumers take forms by tag.
- Status 21.12.2026 (origin): tag `v0.17.1` exists (d3df705d); a pins-only patch that follows fs-kernel-components `v0.12.1`. Source: `CHANGELOG.md`.

## Known gap

Blinc boundary: forms draws through the Blinc git dependency (`fs-forms-run`, `fs-forms-simple`) and `fs-forms-bind` takes `fs-components-commands` by git tag, so nothing is published until Blinc is on crates.io. The CHANGELOG names it the exception "Blinc boundary". Accepted for the first release; ends when Blinc is published. See [Blinc boundary](../rules/blinc-boundary.md).

## Open items

The list is `CHECKLIST.md` in the repo. One line that matters here: `fs-forms-bind` goes to the registry once `fs-components-commands` comes from the registry on both sides; until then no forms crate is published.
