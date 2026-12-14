---
type: Repo
title: "fs-tool-capture"
description: "Command line tool fs-tool-capture: screenshots of windows (own programs), consent for whole screens."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-tool-capture
tags: [capture, tool]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-capture/blob/unreviewed/tool-capture-001/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-tool-capture/blob/unreviewed/tool-capture-001/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:34:53Z"}
---

# fs-tool-capture

## What it is

The command line tool of the FreeSynergy capture family. It takes screenshots of single windows, collects them in a session folder and bundles them as a ZIP. A whole screen is captured only with the explicit flag `--full-screen`. The README states that it is the only package of the family that can read a screen, and that it is meant for a person, a test VM or a CI runner.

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
- `README.md`
- `deny.toml`
- `scripts/`
- `src/`
- `tests/`

## Licence

MIT OR Apache-2.0, per `README.md` and `Cargo.toml` (`package.license`). GitHub reports the repository licence as Apache-2.0; both `LICENSE-APACHE` and `LICENSE-MIT` are present at the top level. The two sources differ; not resolved here.

## Open items

No checklist file on origin.

## Last push

2026-12-10 (GitHub `pushedAt`: 2026-12-10T17:42:18Z). Note: the default branch of this repo is `unreviewed/tool-capture-001`, not `main`; the listing and the date refer to that branch.
