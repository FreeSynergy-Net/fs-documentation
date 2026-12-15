---
type: Repo
title: "fs-lib-sun"
description: "Library for sun times at a point and a 24-hour window, polar day and night as answers; first slice on main, no tag, prayer-time methods still open."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-sun
tags: [sun, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/ccc6a895/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/ccc6a895/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/ccc6a895/CHANGELOG.md
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-lib-sun

## What it is

A small library: sunrise, sunset, solar noon, dawn and dusk at a geographic point for a 24-hour window. The first slice (LU-1) is landed on `main` (head ccc6a895), not released.

Crate `fs-sun`:

- The trait `SunSource` with one implementation `SolarPositioning`, which wraps the NREL Solar Position Algorithm through the crate `solar-positioning` 0.8.0 (pinned exactly).
- Polar day and polar night are answers, not errors: the event is `At`, `Always` or `Never`.
- Horizons are named angles (`Measure` in degrees); the four well-known ones are one data table. No float appears in a public signature.
- Answers are in UTC to the whole second; no time-zone arithmetic, no holidays, no prayer-time methods yet.
- Tests compare with published values of the US Naval Observatory (four places, two near the date line, one polar in both seasons).

## Contents

At the head of `main`: `.cargo/`, `.github/`, `.gitattributes`, `.gitignore`, `CHANGELOG.md`, `CHECKLIST.md`, `Cargo.toml`, `Cargo.lock`, `README.md`, `SECURITY.md`, `clippy.toml`, `LICENSE-APACHE`, `LICENSE-MIT`, `crates/` (`fs-sun`).

## Licence

MIT OR Apache-2.0 (README); `LICENSE-APACHE` and `LICENSE-MIT` at the top level. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version 0.0.1, "not released" (CHANGELOG), no tag. The first slice LU-1 is landed: `main` is ccc6a895, which is the head of `unreviewed/lu1-init` (verified on origin, 2026-12-15). No `[patch]` block on `main`; `fs-kernel-types` 0.1.13 from the registry.
- Last push: 2026-12-15T03:09:47Z. A branch `unreviewed/checklist-c1-research` (85146b5c) is open.

## Open items

Unchecked lines of `CHECKLIST.md` on `main` (ccc6a895), first ones verbatim:

- [ ] OB-6: adapter (candidate crate `salah`): sun times by point and day; prayer-time calculation methods as named data, never as code; conformance kit run.
- [ ] LU-1 review: an Opus trait review of `SunSource`, `SunEvent` (`At | Never | Always`) and `Horizon` before the first tag.
- [ ] Conformance kit for `SunSource` run by every implementor; today the tests only run `SolarPositioning`.
- [ ] N1: `SunSource` moves to an interface crate once weather or a second source uses it.
