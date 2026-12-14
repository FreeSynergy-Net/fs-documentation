---
type: Repo
title: "fs-lib-sun"
description: "Library: sunrise, sunset, dawn and nightfall at a point and day, and prayer-time calculation methods as data; nothing built yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-sun
tags: [sun, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/main/scaffold.toml
  - resource: https://github.com/FreeSynergy-Net/fs-lib-sun/blob/main/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:12:03Z"}
---

# fs-lib-sun

## What it is

A library for sunrise, sunset, dawn and nightfall at a point and a day, and for prayer-time calculations whose methods are data. It wraps existing crates behind one small interface and needs only a geographic point. Nothing is built yet.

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
- Last push: 2026-12-14T11:09:45Z (GitHub `pushedAt`).

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] Candidate sun crates: `sunrise` 3.0.0 (MIT, most used, updated 2026-01), `solar-positioning` 0.8.0 (MIT, 2026-11); `spa` is stale. Choose one in the first build. The `salah` crate 0.7.6 (MIT): verify in its source that the named methods (MWL, ISNA, Umm al-Qura) exist before relying on it.
- [ ] OB-6: adapter (candidate crate `salah`, check in OB-0): sun times by point and day; prayer-time calculation methods (MWL, ISNA, Umm al-Qura and others) as named data, never as code; conformance kit run.
- [ ] Name check: settle the repo name by the family rule in OB-0 (it may become part of a family with other sky or time libs).
- [ ] Remove the placeholder `scaffold.toml` in the same commit that adds the first `Cargo.toml`.
