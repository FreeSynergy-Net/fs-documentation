---
type: Decision
title: "Tables: module fs-module-table, program fs-data"
description: "The module for person-defined kinds, records and tables is fs-module-table; the program is fs-data. A Table is a kind of CreativeWork; formulas come later through an existing engine behind our own trait."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-table
  - resource: https://github.com/FreeSynergy-Net/fs-data
---

# Tables: module fs-module-table, program fs-data

- Module: `fs-module-table` (the name `fs-module-data` is not used).
- Program: `fs-data`, description only.
- A Table is a kind of `CreativeWork`, so it can be embedded in a document by reference.
- Spreadsheet formulas are a later kind; the engine is an existing crate behind our own trait, never our own formula language.

Written by the bundle owner from the notes of the advisors and the strategy of 14.12.2026; the cut files are internal, so the sources above are the repos concerned.

## Finding from the first slice (14.12.2026)

The branch of slice T1-a shows two points to settle before the next slice: the checks `check_record` and `check_value` take bare strings (they should take typed values), and measure columns need a dimensions registry in the basic rules.
