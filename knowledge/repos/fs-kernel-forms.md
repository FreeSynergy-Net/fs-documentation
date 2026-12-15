---
type: Repo
title: "fs-kernel-forms"
description: "FreeSynergy Forms: declarative frontend descriptions and the runner that turns them into windows, plus the survey and poll engine; 0.9.0 is tagged, no forms crate is in the registry (Blinc boundary)."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-kernel-forms
tags: [forms, kernel, frontend]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/fd6da591/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/fd6da591/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/fd6da591/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/fd6da591/Cargo.toml
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-kernel-forms

## What it is

Declarative frontend descriptions (forms) and the runner that turns them into windows, plus the survey and poll engine (answers can be named or anonymous). The repository is a library workspace; the one executable host is [fs-starter](fs-kernel-starter.md), which calls `fs-forms-run`. Crates (`crates/`): `fs-forms-core`, `-layout`, `-exchange`, `-store`, `-bind`, `-client`, `-server`, `-run`, `-simple`, `-testdata`, `-bin`, `fs-layouts-rpc`.

## Licence

Apache-2.0 per GitHub metadata; `LICENSE-APACHE` and `LICENSE-MIT` at the top level.

## State

- Version 0.9.0 (`Cargo.toml` on `main`), tag `v0.9.0` at fd6da591 (verified on origin: the tag resolves to the head of `main`, 2026-12-15). Working version, only lightly tested, may change (CHANGELOG).
- 0.9.0 is a breaking minor: it moves to the interfaces and rpc 0.7.0 line and to fs-components 0.8.1 by tag; it adds record mode, the `[form-by-kind]` layout key and the fill `insert` op.
- No forms crate is in the registry: every crate is `publish = false`. Consumers take forms by tag.
- `rust-version` 1.95. No `[patch]` block on `main`.

## Known gap

Blinc boundary: forms 0.9.0 draws through the Blinc git dependency (`fs-forms-run`, `fs-forms-simple`) and `fs-forms-bind` takes `fs-components-commands` by git tag, so nothing is published until Blinc is on crates.io. The CHANGELOG names it the exception "Blinc boundary". Accepted for the first release; ends when Blinc is published. See [Blinc boundary](../rules/blinc-boundary.md).

## Open items

`CHECKLIST.md` at fd6da591 holds 45 unchecked lines. One that matters here: `fs-forms-bind` goes to the registry once `fs-components-commands` comes from the registry on both sides; until then no forms crate is published.
