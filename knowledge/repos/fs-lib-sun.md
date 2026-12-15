---
type: Repo
title: "fs-lib-sun"
description: "Library for sun times at a point and a 24-hour window, polar day and night as answers; first slice on a branch, prayer-time methods still open."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-sun
tags: [sun, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/unreviewed/lu1-init/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/unreviewed/lu1-init/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/unreviewed/lu1-init/CHANGELOG.md
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
---

# fs-lib-sun

## What it is

A small library: sunrise, sunset, solar noon, dawn and dusk at a geographic point for a 24-hour window. On `main` (head 85146b5) the repo is still a skeleton with README, checklist and a placeholder `scaffold.toml`. The first slice (LU-1) is on the branch `unreviewed/lu1-init` (head ccc6a895), not released.

On the branch, crate `fs-sun`:

- The trait `SunSource` with one implementation `SolarPositioning`, which wraps the NREL Solar Position Algorithm through the crate `solar-positioning` 0.8.0 (pinned exactly).
- Polar day and polar night are answers, not errors: the event is `At`, `Always` or `Never`.
- Horizons are named angles (`Measure` in degrees); the four well-known ones are one data table. No float appears in a public signature.
- Answers are in UTC to the whole second; no time-zone arithmetic, no holidays, no prayer-time methods yet.
- Tests compare with published values of the US Naval Observatory (four places, two near the date line, one polar in both seasons).

## Contents

On `main`:

- `.github/`, `.gitattributes`, `.gitignore`
- `CHECKLIST.md`, `README.md`, `SECURITY.md`, `scaffold.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`

The branch adds the Cargo workspace and the crate `fs-sun` with its tests (the file list was not read in full).

## Licence

MIT OR Apache-2.0 (README of the branch); `LICENSE-APACHE` and `LICENSE-MIT` at the top level. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (changelog of the branch, "not released").
- Default branch: `main`. Last push: 2026-12-15T03:03:18Z.
- The branch depends on `fs-kernel-types` 0.1.13 from the registry (the development patch is removed there).

## Open items

Unchecked lines of `CHECKLIST.md` on the branch, first ones verbatim:

- [ ] OB-6: adapter (candidate crate `salah`, check in OB-0): sun times by point and day; prayer-time calculation methods (MWL, ISNA, Umm al-Qura and others) as named data, never as code; conformance kit run.
- [ ] LU-1 review: an Opus trait review of `SunSource`, `SunEvent` (`At | Never | Always`) and `Horizon` before the first tag.
- [ ] Conformance kit for `SunSource` (feature `conformance`, rules: sunrise before sunset, noon between them, polar answers, whole seconds) run by every implementor; today the tests in `crates/fs-sun/tests` only run `SolarPositioning`.
- [ ] N1: `SunSource` moves to an interface crate once weather or a second source uses it (then `fs-sun` keeps only the adapter).
- [ ] LU-2 (OB-6): prayer methods (MWL, ISNA, Umm al-Qura, ...) as data over `salah`, high-latitude rule as data. Not in the first slice.
