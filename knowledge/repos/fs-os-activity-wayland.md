---
type: Repo
title: "fs-os-activity-wayland"
description: "Activity source adapter for Linux with Wayland: active, idle and presenting flags only; idea and open items, no code yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-os-activity-wayland
tags: [activity, adapter, module]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-os-activity-wayland/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-os-activity-wayland/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-os-activity-wayland/blob/main/scaffold.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:11:03Z"}
---

# fs-os-activity-wayland

## What it is

An adapter that tells the rest module whether the person is active or idle on Linux with Wayland, and whether a presentation or call is running. Per the README it answers only "active", "idle since" and "presenting / in a call / fullscreen", never keystrokes, content, window titles or program names. The checklist plans it as one adapter per operating system behind the shared activity source interface.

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
- Last push: 2026-12-14 (GitHub `pushedAt`: 2026-12-14T11:09:54Z).

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] Candidate crates: `wayland-protocols` 0.32.13 (MIT, has the `ext_idle_notify` client side) and `ashpd` 0.14.3 (MIT) for the portal inhibit state; no ready crate for the ScreenSaver inhibit state was found.
- [ ] RB-2: adapter over the Wayland `ext-idle-notify-v1` protocol (check for an existing client crate first) plus the freedesktop ScreenSaver / portal inhibit state for "presenting"; implements the activity source interface of fs-kernel-interfaces (RB-1) and runs its conformance kit; the answer carries only active / idle since / presenting flags.
- [ ] Windows job: this package is Linux-only. Keep the Windows job green by making the crate compile on Windows too (platform-specific code behind `cfg(target_os = "linux")`, an unavailable-source answer elsewhere), not by leaving the package out of the Windows check: only the user may decide to leave a package out, with the reason written next to the setting.
- [ ] RB-0: survey of the idle crates and signals (compositors that lack the protocol answer "unavailable", never a guess).
- [ ] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml`.
