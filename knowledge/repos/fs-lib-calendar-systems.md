---
type: Repo
title: "fs-lib-calendar-systems"
description: "Library: converts a day between calendar systems and computes Western and Orthodox Easter, wrapping existing crates; nothing built yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems
tags: [calendar, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/main/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-lib-calendar-systems/blob/main/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:12:03Z"}
---

# fs-lib-calendar-systems

## What it is

A library that converts a day between calendar systems (Hebrew, Islamic, Julian, Coptic, Ethiopian, Persian, Chinese and more) and computes the standard movable dates (Western and Orthodox Easter). It wraps existing crates behind one small interface. It knows nothing about holidays, regions or people. Nothing is built yet.

## Contents

- `.github/`
- `.gitattributes`
- `.gitignore`
- `CHECKLIST.md`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `SECURITY.md`
- `scaffold.toml`

## Licence

`LICENSE-APACHE` and `LICENSE-MIT` exist at the top level (dual licence). The README does not name a licence and there is no `Cargo.toml`. GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (`scaffold.toml`, `[program] version`; placeholder until the first crate exists).
- Default branch: `main`.
- Last push: 2026-12-14T11:09:42Z (GitHub `pushedAt`).

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] Confirmed: `icu_calendar` 2.4.0 (Unicode-3.0 licence) offers Hebrew, Julian, Coptic, Ethiopian, Persian, Chinese, Dangi and Japanese; the Islamic calendar is `Hijri` (its variants are deprecated aliases). The `computus` crate 2.0.0 (MIT) has Gregorian and Julian Easter only: the Orthodox date is our mapping of the Julian result to Gregorian.
- [ ] OB-1: adapter over `icu_calendar` and a computus crate: a calendar system is a name from data mapping to an ICU4X calendar; a system date converts to and from the shared date type; Western and Orthodox Easter (Orthodox = Julian computus mapped to Gregorian); conformance kit run; no own calendar arithmetic.
- [ ] Confirm in OB-0 which calendar systems the ICU4X crate really offers (Hebrew, Islamic variants, Julian, Coptic, Ethiopian, Chinese, Persian).
- [ ] Name check: if three or more libs of this family exist, name them with the family word (settled in OB-0).
- [ ] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml`.
