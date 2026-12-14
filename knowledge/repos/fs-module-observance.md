---
type: Repo
title: "fs-module-observance"
description: "Observance module: holidays, feasts, rest times and food rules by region and tradition; nothing built yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-observance
tags: [observance, module, holidays]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-observance/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-observance/blob/main/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-observance/blob/main/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:12:03Z"}
---

# fs-module-observance

## What it is

The observance module: the one source of truth for what is observed where and when, namely public holidays by region, feasts and fasts by tradition, rest times and food rules. Date rules are objects and rule sets are named data. It holds no person and no practice; a person's own practice lives in the person module under strict rules. Nothing is built yet.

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
- Last push: 2026-12-14T11:09:51Z (GitHub `pushedAt`).

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] Rule shape of the data package (for the importer): per country `holidays` > country > `names`, `dayoff`, `zones`, `langs`, `days` (or `states`); examples: fixed date `10-03`, Easter offset `easter -2`, nth weekday `2nd sunday in May`, relative `3rd sunday after 09-01`. Countries needed first: DE (16 states), AT (9), CH (26 cantons), US (51 incl. DC): all present upstream.
- [ ] OB-2: module core: base kind `Observance` with kinds `Holiday` (public holiday, feast), `FastPeriod`, `RestTime`, `FoodRule`; date rules as objects behind one trait (fixed date, Easter offset, nth weekday, date in a calendar system, announced date); commands `observance.on` (day + place or region; public holidays only unless a tradition is asked for by name), `observance.list`, `observance.get`; importer that turns the rules of the data package `fs-data-holidays` into records (public holidays of DE with all Laender, AT, CH, US with all states). Waits for OB-1 (calendar systems lib) and the place service.
- [ ] OB-3: crate `fs-observance-conditions`: leaf condition kinds `observance.public-holiday` and `observance.named`; place and time only through the released `ConditionSpec::about` facts; answer Open for no place, a region without a rule set, or a date not yet announced.
- [ ] OB-4: traditions and their feasts and fasts as data (Western and Orthodox Christian, Jewish, Islamic main dates), including announced dates shown as "expected" until announced.
- [ ] OB-5: condition kind `observance.practice`: the answer follows the visibility of the ASKING person (a share not given answers Open, the same as no practice), so it is no oracle; no service seat may read a practice. Full review before release (sensitive data).
- [ ] Local corrections of imported rules stay in the data package (or as records carrying the same licence object), never mixed into code.
- [ ] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml`.
- [ ] Release caller (package build) once OB-2 has content.
