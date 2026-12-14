---
type: Repo
title: "fs-weather"
description: "Weather program: forecasts for places with the source of each forecast shown; data only, no code of its own."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-weather
tags: [weather, program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-weather/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-weather/blob/main/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-weather/blob/main/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:12:03Z"}
---

# fs-weather

## What it is

The weather program: places, forecasts for the next days, and the source of each forecast, always shown. It has no code of its own: only Forms, a manifest, texts, icon names and sample data over the weather module `fs-module-weather`. Nothing is built yet.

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

- Version: 0.0.1 (`scaffold.toml`, `[program] version`; placeholder, no program version built yet).
- Default branch: `main`.
- Last push: 2026-12-14T11:09:36Z (GitHub `pushedAt`).

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] Show the source credit with a link to its licence on every forecast view, and never use the name or logo "Yr" (MET Norway terms).
- [ ] WX-4: program 0.1.0 as data only: forms (places list with "add a place", forecast view for today and the next days, time bars of temperature and precipitation), settings (sources list, unit display, coarsening that may only get coarser, cache time), manifest, texts, icon names (freedesktop `weather-*`), sample data (3 places + one fixed recorded forecast, no network). Waits for WX-3 (fs-module-weather).
- [ ] The source's attribution (licence) is visible on every forecast view.
- [ ] Time-bar / chart component: use the existing one; if none fits, open a card at the components repo, never draw in this repo.
- [ ] Alerts view: later, after the alert module exists (WX-8).
- [ ] Release caller (package build) once WX-4 has content.
