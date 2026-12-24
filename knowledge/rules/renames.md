---
type: Rule
title: "A rename moves the thing and fixes every reference"
description: "German names are renamed when a session touches them; a rename fixes every reference in the same go, and no compatibility symlink or old name stays."
status: stable
sources:
  - resource: "CLAUDE.md#1"
x-claude-md-section: "CLAUDE.md section 1"
verified:
  - {by: "process:c8-okf-pointer-check", at: "2026-12-24T13:52:36Z"}
---

# A rename moves the thing and fixes every reference

Section 0 of CLAUDE.md (user 14.12.2026 and 15.12.2026) says:

- German tool, script, workflow and test-file names are renamed when a session uses or touches them (`git mv`, update every reference, small branch, no extra card).
- A rename moves the thing and fixes EVERY reference in the same go, in live files and history alike. No compatibility symlink and no leftover old name is kept.

Example, done 15.12.2026: the scratch notes folder `ideen` became `ideas`, with no symlink; every reference in notes, scripts, checklists and handoffs was replaced in the same go. A page that names the old folder must be changed in the same go.

See also: [Language: English, always](language.md).
