---
type: Rule
title: "A rename moves the thing and fixes every reference"
description: "German names are renamed when a session touches them; a rename fixes every reference in the same go, and no compatibility symlink or old name stays."
status: draft
sources:
  - resource: "CLAUDE.md#0"
x-claude-md-section: "0"
---

# A rename moves the thing and fixes every reference

Section 0 of CLAUDE.md (user 14.12.2026 and 15.12.2026) says:

- German tool, script, workflow and test-file names are renamed when a session uses or touches them (`git mv`, update every reference, small branch, no extra card).
- A rename moves the thing and fixes EVERY reference in the same go, in live files and history alike. No compatibility symlink and no leftover old name is kept.

Example in progress: the scratch folder `.scratch/ideen` is now `.scratch/ideas`. C5 does the move after the 0.7.0 landings; until then pages may still show the old path. No page of this bundle names the old path today (checked 15.12.2026); a page that does must be changed in the same go.

See also: [Language: English, always](language.md).
