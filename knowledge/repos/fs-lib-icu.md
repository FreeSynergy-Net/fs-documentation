---
type: Repo
title: "fs-lib-icu"
description: "Library that formats dates, times, month and weekday names, decimal separator and plurals over ICU4X; first slice on main, no tag, not a package yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-icu
tags: [locale, formats, library]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-icu/blob/7020db9/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-icu/blob/7020db9/CHECKLIST.md
generated: {by: "process:okf-round13", at: "2026-12-16T17:00:00Z"}
---

# fs-lib-icu

## What it is

An adapter behind the `Formats` port of fs-kernel-types: it maps the Unicode locale data (CLDR) through the existing crate `icu` (ICU4X). No foreign type is in its interface. It stores nothing, reads no settings and holds no texts.

Crate `fs-icu`: date, time, local date-time, month and weekday names, decimal separator and plurals for the shipped languages; another language gets the neutral form. The list of languages is `crates/fs-icu/data/languages.txt`.

## Licence

MIT OR Apache-2.0.

## State

- On `main` (7020db9), no tag, not yet a package. `fs-kernel-types` 0.1.16 from the registry.

## Open items

The list is `CHECKLIST.md` in the repo. Among them: release as a CI-built library package; compiled locale data for only the shipped languages; instants with offset and durations.
