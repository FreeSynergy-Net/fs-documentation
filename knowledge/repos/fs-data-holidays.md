---
type: Repo
title: "fs-data-holidays"
description: "Holiday rule sets as data (public holidays by region, CC BY-SA 3.0 kept apart from code); nothing imported yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-data-holidays
tags: [holidays, data, licence]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-data-holidays/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-data-holidays/blob/main/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-data-holidays/blob/main/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:12:03Z"}
---

# fs-data-holidays

## What it is

A data package of public-holiday rules by region (country and subdivision). It holds data only, no code. The rules come from the project `date-holidays` by commenthol; the README treats the data as CC BY-SA 3.0, the stricter of two conflicting upstream statements. Nothing is imported yet.

## Contents

- `.github/`
- `.gitattributes`
- `.gitignore`
- `CHECKLIST.md`
- `LICENSE-CC-BY-SA-3.0.txt`
- `NOTICE.md`
- `README.md`
- `SECURITY.md`
- `scaffold.toml`

## Licence

The data is treated as CC BY-SA 3.0. The legal text is in `LICENSE-CC-BY-SA-3.0.txt`, and `NOTICE.md` is present. The README says the upstream README states CC BY-SA 3.0 while the upstream `LICENSE` file states CC BY-SA 4.0 for `holidays.yaml`; this is still open (see Open items). The README states that share-alike binds this data and its changes only, not code that reads it. No `LICENSE` file named exactly `LICENSE` exists. GitHub's `licenseInfo` is null. Code licence: not stated (no code in this repo).

## State

- Version: 0.0.1 (`scaffold.toml`, `[program] version`; data package, no `Cargo.toml`).
- Default branch: `main`.
- Last push: 2026-12-14T11:09:48Z (GitHub `pushedAt`).

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] Scan the per-file attribution headers of the countries we import (DE, AT, CH, US) and keep each file's own attribution line with it; no per-file licence line was found in these four.
- [ ] Decision ([role], 14.12.2026): the package stays on CC BY-SA 3.0 as the upstream README says; NOTICE.md names both upstream statements (README 3.0, LICENSE 4.0 for `holidays.yaml`). A note to upstream about the inconsistency is low priority.
- [ ] OB-0: resolve the licence conflict in the source: README says CC BY-SA 3.0 for `holidays.json` and `data/countries/*.yaml`, LICENSE says CC BY-SA 4.0 for `holidays.yaml` and lists CC BY-SA 3.0 attributions. Ask upstream (a request from the person's own profile, never from the bot) and scan the per-file headers of the countries we import; until answered nothing is imported. Then decide the import form (our named data with a licence object per rule set).
- [ ] OB-2: first rule sets: DE (all Laender), AT, CH, US (all states), imported from the source with attribution; the importer lives in fs-module-observance, this repo holds only data.
- [ ] Package notes (metainfo description, README, licence object) name the licence, the source and that share-alike binds the data only.
- [ ] Local corrections of rules are records in this package under the same licence, never code elsewhere.
- [ ] Cross-check the rules against a second, independently licensed source in tests (no code from it in our tree).
