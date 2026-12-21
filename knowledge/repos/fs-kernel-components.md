---
type: Repo
title: "fs-kernel-components"
description: "Shared UI components of FreeSynergy on Blinc: widgets, charts, workbenches and the component catalog; 0.8.1 is tagged, only the eight Blinc-free crates go to the registry."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-kernel-components
tags: [components, kernel, frontend]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-components/blob/v0.8.1/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-components/blob/v0.8.1/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-components/blob/v0.8.1/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-components/blob/main/CHECKLIST.md
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-kernel-components

## What it is

The shared pieces of the screen (search field, tree, list, calendar grid, lightbox, charts, workbenches) built on the GUI framework Blinc. They know nothing about our programs: a list gets rows and shows them; words always come from the caller. A workspace of about 30 crates under `crates/` (`fs-components-*`, `fs-settings`, `fs-notification`, `fs-admin-frontend`). Used by [fs-kernel-forms](fs-kernel-forms.md) and the [starter](fs-kernel-starter.md).

## Licence

Apache-2.0 per GitHub metadata; `LICENSE-APACHE` and `LICENSE-MIT` at the top level.

## State

- Version 0.8.1 (`Cargo.toml` on `main`), tag `v0.8.1` at 3286eb70 (verified on origin, 2026-12-15). `main` has moved on (head b5ae0470). `rust-version` 1.95; no `[patch]` block on `main`.
- Registry: exactly eight crates carry `publish = ["freesynergy"]` (the ones whose whole dependency closure has no Blinc): `fs-components-contract`, `-catalog`, `-commands`, `-editor`, `-mf2`, `-words`, `fs-notification`, `fs-settings`. Every other crate is `publish = false` (CHANGELOG 0.8.1).
- Blinc comes from one place, a pinned tag (`fs-blinc-3.5`) in the workspace `Cargo.toml`.
- The README still says "Latest tag v0.0.28" (out of date against the tags).
- Status 21.12.2026 (origin): tag `v0.12.1` exists (57d43fa3). `main` has the Secret field (`AskKind::Secret`, the entry `SecretInput`, the port `SecretSink`; the text goes straight to the vault, only an id travels); source: `CHANGELOG.md` section 0.13.0 on `main`, no `v0.13.0` tag yet.

## Known gap

Blinc boundary: Blinc is not on crates.io, and a published crate would lose its git source (cargo would take a different crate of the same name), so every crate that reaches Blinc stays unpublished and the crates above take it by git tag. Accepted for the first release; ends when Blinc is published. See [Blinc boundary](../rules/blinc-boundary.md). A card in `CHECKLIST.md` asks to split the Blinc-free part out of `fs-components-form` and `-sound` so forms can take them from the registry.

## Open items

`CHECKLIST.md` on `main` holds 57 unchecked lines (not copied here).
