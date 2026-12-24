---
type: Repo
title: "fs-kernel-types"
description: "The small exact values every program shares (e-mail, phone, name, address, place, date, language, link, image, key, choice ...), each checked the same way everywhere, with their wire schema, the zone type, the records contract and the conformance frame; 0.2.6 tagged."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-kernel-types
tags: [types, values, kernel]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/b4be976/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/b4be976/CHANGELOG.md
generated: {by: "process:c8-okf-kernel-pages", at: "2026-12-24T13:43:04Z"}
verified:
  - {by: "process:c8-okf-measured-at-origin", at: "2026-12-24T13:52:36Z"}
---

# fs-kernel-types

## What it is

The values that all programs exchange, as one library with no FreeSynergy dependency: e-mail address, phone number, name, postal address, place (`geo:` point and named location), date and date-time, instant, zone, language, link, image, key, choice, keyword and more. An e-mail address, a time zone or a reference to a person means the same thing in every program and is checked the same way. It sits below the interface contracts, the object store and the calendar adapter.

## Crates (workspace version 0.2.6 at origin/main b4be976)

- `fs-types`: the basic types and their wire schema (Cap'n Proto, generated code committed).
- `fs-time-zone`: the zone (UTC or IANA) that converts a wall-clock time to UTC and back, and the source of zones.
- `fs-records`: the one way every program lets a frontend READ its records (the trait and its kit).
- `fs-conformance`: the frame of every conformance run: suites of rules, mutants that prove the rules can fail, reports.
- `regenerate`: regenerates the committed Rust code of fs-types from its schema with our own compiler.
- `repo-gates`: checks of this repository itself (version = tag, path dependency versions, licence copies, placement of the conformance code).

## State

- The newest tag is `v0.2.6` (release commit b4be976, version 0.2.5 to 0.2.6). The README still says "Version 0.1.2" (stale).
- Consumers pin it from the registry (`fs-types` 0.2); a change of a value is a breaking release for all consumers in one wave.

## Open items

The list is `CHECKLIST.md` in the repo.
