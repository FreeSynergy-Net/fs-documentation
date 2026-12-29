---
type: Decision
title: "CI gap: the fs_os_fake rows of fs-core-os never run"
description: "The cfg that switches on the OS stand-in is never set in CI, so the kit rows that need it are not run."
status: draft
sources:
  - resource: "internal finding of 29.12.2026 (not public)"
---

# CI gap: the fs_os_fake rows of fs-core-os never run

1. Finding: the cfg `fs_os_fake` is never set by the shared check workflow, so the kit rows of `fs-core-os` that sit behind it do not run in CI. Green CI there proves less than it looks.
2. The same holds for any repo whose rows sit behind a cfg that CI does not set (the capture natives use it too).
3. Fix (card to the owner of the shared check workflow): an opt-in input that sets the RUSTFLAGS cfg per repo.
4. Until then a repo with such rows must say so in its CHECKLIST and run them in another way.

Written by the bundle owner with the help of an AI assistant (Claude).
