---
type: Rule
title: "Blinc boundary (known gap)"
description: "Until Blinc is on crates.io, the starter, forms and components link each other by git tag; an accepted, named exception to the registry-only pins, with an end condition."
status: draft
sources:
  - resource: "CLAUDE.md#5"
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/fd6da591/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/fd6da591/CHECKLIST.md
x-claude-md-section: "CLAUDE.md section 5"
---

# Blinc boundary (known gap)

The rule behind it stands only in `CLAUDE.md` section 5 (foreign code is never forked or put into our registry as our own version; changes stay in wrappers and settings of our own crates). This page is a pointer and never a copy; if they ever differ, `CLAUDE.md` is right. See [Foreign code](foreign-code.md).

## The known gap

Blinc, the GUI framework under [fs-kernel-components](../repos/fs-kernel-components.md), is not on crates.io yet, and our registry must not carry a copy of it. So the crates that reach Blinc cannot be served from the registry, and the crates above them take them by git tag:

- [fs-kernel-forms](../repos/fs-kernel-forms.md) 0.9.0: no forms crate is published (`publish = false`); the CHANGELOG names it the exception "Blinc boundary". Consumers take forms by tag `v0.9.0`; forms itself takes fs-components by tag `v0.8.1`.
- [fs-kernel-starter](../repos/fs-kernel-starter.md) 0.7.0 (release branch, not landed): the starter binary links `fs-forms-run` and `fs-components` by git tag (forms v0.9.0, components v0.8.1) with a `[patch.freesynergy]` block; the host crate `fs-starter-host` is registry-only (no component crates), as reported by C1. Origin check: see the starter page.

## Status and end

- Accepted for the first release (starter 0.7.0, forms 0.9.0). C4's weekly Blinc check watches it (CLAUDE.md section 5: follow upstream in a short rhythm, never stay on an old state).
- It ends when Blinc is published; then the git-tag links are replaced by registry pins. The card is in the starter's `CHECKLIST.md`: "Blinc boundary: remove the git-tag links" (on the release branch, not on `main`). The forms card for `fs-forms-bind` (registry once `fs-components-commands` comes from the registry) is on forms `main`.

Written with the help of an AI assistant (Claude).

Exception text no longer in the rule files, decision open (keep, deprecate or reword: asked of pair 1, with the page three-roles).
