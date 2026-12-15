---
type: Repo
title: "fs-lib-calendar-systems"
description: "Library converting days between calendar systems through one registry over ICU4X and computing Western and Orthodox Easter; first slice on a branch."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems
tags: [calendar, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/unreviewed/lc1-init/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/unreviewed/lc1-init/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/unreviewed/lc1-init/CHANGELOG.md
generated: {by: "process:okf-seed-interim", at: "2026-12-15T04:20:00Z"}
---

# fs-lib-calendar-systems

## What it is

A small library that converts a day between calendar systems and computes the movable dates of Western and Orthodox Easter. It knows nothing about holidays, regions or people. On `main` (head 1ed2c89) the repo is a skeleton with README, checklist and a placeholder `scaffold.toml`; the first slice (LC-1) is on the branch `unreviewed/lc1-init` (head 4b486394), not released.

On the branch, crate `fs-calendar-systems`:

- `CalendarSystem` is a checked BCP 47 `-u-ca-` keyword, resolved by ONE registry to an object behind the trait `System`; 15 systems are built and tested. The registry rows are one table in the code (a card asks whether they become a catalog entry).
- `SystemDate` is a day that exists in its system and converts to and from the shared `Date` of `fs-kernel-types`.
- `Computus` has the objects `Western` and `Orthodox`; Orthodox Easter is the Julian result of the `computus` crate mapped to Gregorian.
- It stands on `icu_calendar` (ICU4X, Unicode-3.0 data licence) and `computus`, both pinned exactly; none of their types is in the interface. No own calendar arithmetic. Failures are coded; the conformance rows are in a kit module.

## Contents

On `main`:

- `.github/`, `.gitattributes`, `.gitignore`
- `CHECKLIST.md`, `README.md`, `SECURITY.md`, `scaffold.toml`
- `LICENSE-APACHE`, `LICENSE-MIT`

The branch adds the Cargo workspace and the crate with its tests (the file list was not read in full).

## Licence

MIT OR Apache-2.0 (README of the branch); `LICENSE-APACHE` and `LICENSE-MIT` at the top level. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (changelog of the branch, "not released").
- Default branch: `main`. Last push: 2026-12-15T02:16:21Z.
- Open before `main`: review and a green Windows CI run.

## Open items

Unchecked lines of `CHECKLIST.md` on the branch, first ones verbatim:

- [ ] OB-1 (LC-1 built on branch unreviewed/lc1-init, 15.12.2026; open: review, CI green on Windows, then `main`): adapter over `icu_calendar` and a computus crate.
- [ ] Review: the month number of a `SystemMonth` is the ICU4X month number (Hebrew Tishri = 1, leap Adar I = leap 5, Chinese leap months repeat the number they follow); decide whether programs need named months instead.
- [ ] A day outside the years 0000 to 9999 of `fs_kernel_types::Date`, or outside -9999..9999 of a system, is refused (`OutOfRange`); ask whether ancient dates need a wider date type in fs-kernel-types.
- [ ] LC-2: helpers for anniversaries (next_after, age_on, missing-day rule as data) once OB-2 needs them.
- [ ] N1: the Easter tables in `tests/data` come from one non-independent source (Wikipedia / van Gent); add a second source before release.
