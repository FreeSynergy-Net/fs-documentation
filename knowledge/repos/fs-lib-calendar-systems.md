---
type: Repo
title: "fs-lib-calendar-systems"
description: "Library converting days between calendar systems through one registry over ICU4X and computing Western and Orthodox Easter; first slice on main, no tag."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems
tags: [calendar, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/4b486394/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/4b486394/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/4b486394/CHANGELOG.md
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-lib-calendar-systems

## What it is

A small library that converts a day between calendar systems and computes the movable dates of Western and Orthodox Easter. It knows nothing about holidays, regions or people. The first slice (LC-1) is landed on `main` (head 4b486394), not released.

Crate `fs-calendar-systems`:

- `CalendarSystem` is a checked BCP 47 `-u-ca-` keyword, resolved by ONE registry to an object behind the trait `System`; 15 systems are built and tested. The registry rows are one table in the code (a card asks whether they become a catalog entry).
- `SystemDate` is a day that exists in its system and converts to and from the shared `Date` of `fs-kernel-types`.
- `Computus` has the objects `Western` and `Orthodox`; Orthodox Easter is the Julian result of the `computus` crate mapped to Gregorian.
- It stands on `icu_calendar` (ICU4X, Unicode-3.0 data licence) and `computus`, both pinned exactly; none of their types is in the interface. No own calendar arithmetic. Failures are coded; the conformance rows are in a kit module.

## Contents

At the head of `main`: `.cargo/`, `.github/`, `.gitattributes`, `.gitignore`, `CHANGELOG.md`, `CHECKLIST.md`, `Cargo.toml`, `Cargo.lock`, `README.md`, `SECURITY.md`, `clippy.toml`, `LICENSE-APACHE`, `LICENSE-MIT`, `crates/` (`fs-calendar-systems`).

## Licence

MIT OR Apache-2.0 (README); `LICENSE-APACHE` and `LICENSE-MIT` at the top level. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version 0.0.1, "not released" (CHANGELOG), no tag. The first slice LC-1 is landed: `main` is 4b486394, which is the head of `unreviewed/lc1-init` (verified on origin, 2026-12-15). No `[patch]` block on `main`; `fs-kernel-types` 0.1.13 from the registry. `rust-version` 1.89.
- Last push: 2026-12-15T03:09:48Z. A branch `unreviewed/checklist-c1-research` (1ed2c89e) is open.

## Open items

Unchecked lines of `CHECKLIST.md` on `main` (4b486394), first ones verbatim:

- [ ] Review: the month number of a `SystemMonth` is the ICU4X month number; decide whether programs need named months instead.
- [ ] A day outside the years 0000 to 9999 of `fs_kernel_types::Date` is refused (`OutOfRange`); ask whether ancient dates need a wider date type.
- [ ] LC-2: helpers for anniversaries (next_after, age_on, missing-day rule as data) once OB-2 needs them.
- [ ] N1: the Easter tables in `tests/data` come from one non-independent source; add a second source before release.
