---
type: Repo
title: "fs-os-activity-windows"
description: "Activity source adapter for Windows: active, idle and presenting flags only; idea and open items, no code yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-os-activity-windows
tags: [activity, adapter, module]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-os-activity-windows/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-os-activity-windows/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-os-activity-windows/blob/main/scaffold.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:11:03Z"}
---

# fs-os-activity-windows

## What it is

An adapter that tells the rest module whether the person is active or idle on Windows, and whether a presentation or focus-assist state is on. Per the README it answers only "active", "idle since" and "presenting / in a call / fullscreen", never keystrokes, content, window titles or program names. The checklist plans it as one adapter per operating system behind the shared activity source interface.

## Contents

- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHECKLIST.md`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `SECURITY.md`
- `scaffold.toml`

## Licence

MIT OR Apache-2.0 is not stated in the README; the README names no licence. Both `LICENSE-APACHE` and `LICENSE-MIT` exist at the top level and there is no plain `LICENSE` file. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 in `scaffold.toml` (placeholder; no `Cargo.toml` yet, the README says nothing is built).
- Default branch: `main`.
- Last push: 2026-12-14 (GitHub `pushedAt`: 2026-12-14T11:09:57Z).

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] Candidate crate: `windows-sys` 0.101.0 (MIT or Apache-2.0) for the last-input time; no ready crate for the presentation / focus-assist state was found, so check the system API directly.
- [ ] RB-2: adapter using the last-input time of the system and the presentation / focus-assist state (check for an existing crate first); implements the activity source interface of fs-kernel-interfaces (RB-1) and runs its conformance kit; the answer carries only active / idle since / presenting flags.
- [ ] Linux job: this package is Windows-only. Keep the Linux check green by making the crate compile on Linux too (platform-specific code behind `cfg(windows)`, an unavailable-source answer elsewhere).
- [ ] RB-0: survey of the Windows signals and crates.
- [ ] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml`.
