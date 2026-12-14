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
verified:
  - {by: "process:origin-second-pass", at: "2026-12-14T18:00:00Z"}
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

MIT OR Apache-2.0, per `README.md` and `Cargo.toml` (`[workspace.package] license`). Both `LICENSE-APACHE` (11357 bytes) and `LICENSE-MIT` (1081 bytes) exist at the top level and there is no plain `LICENSE` file, so GitHub's detector reports only Apache-2.0: the dual licence is consistent, the GitHub label shows one half of it.

## Open items

No checklist file on origin.

## Last push

2026-12-10 (GitHub `pushedAt`: 2026-12-10T17:42:18Z). Note: the default branch of this repo is `unreviewed/tool-capture-001`, not `main`; the listing and the date refer to that branch.
