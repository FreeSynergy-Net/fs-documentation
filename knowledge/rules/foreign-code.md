---
type: Rule
title: "Foreign code: never rebuild, always follow upstream"
description: "Foreign code is never changed or forked; changes stay in wrappers, adapters and settings in our own crates."
status: stable
sources:
  - resource: "CLAUDE.md#5"
x-claude-md-section: "CLAUDE.md section 5"
verified:
  - {by: "process:c8-okf-pointer-check", at: "2026-12-24T14:30:00Z"}
---

# Foreign code: never rebuild, always follow upstream

Foreign code is never changed or forked; changes stay in wrappers, adapters and settings in our own crates.

The rule itself stands only in `CLAUDE.md` section 5. This page is a pointer and never a copy; if they ever differ, `CLAUDE.md` is right.
