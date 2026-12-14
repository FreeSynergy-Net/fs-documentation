---
type: Repo
title: "fs-module-capture"
description: "Module capture: stills and streams of screens and windows."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-capture
tags: [capture, module]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-capture/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-capture/blob/main/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:34:53Z"}
---

# fs-module-capture

## What it is

The FreeSynergy module for screen contents. It takes screenshots of whole screens or single windows into a session folder, lets a person look at and delete them, and bundles them as one ZIP (Windows and Linux). It provides the library with the picture-source trait `CaptureSource` (the `xcap` adapter is opt-in, `FakeSource` serves fixed pictures for tests) and the read-only service `fs-capture-service`, which lists existing screenshots and takes none.

## Contents

- `.cargo/`
- `.config/`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `Cargo.lock`
- `Cargo.toml`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.de.md`
- `README.md`
- `catalog/`
- `crates/`
- `deny.toml`
- `metainfo.xml`
- `module.toml`
- `scripts/`
- `texts/`

## Licence

MIT OR Apache-2.0, per `README.md` and `Cargo.toml` (`[workspace.package] license`). GitHub reports the repository licence as Apache-2.0; both `LICENSE-APACHE` and `LICENSE-MIT` are present at the top level. The two sources differ; not resolved here.

## Open items

No checklist file on origin.

## Last push

2026-12-10 (GitHub `pushedAt`: 2026-12-10T19:07:57Z, default branch `main`).
