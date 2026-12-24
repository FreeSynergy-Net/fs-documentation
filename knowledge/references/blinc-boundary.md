---
type: Reference
title: "Blinc boundary (known gap)"
description: "State page: until Blinc is on crates.io, forms and the starter take the component crates by git tag (v0.16.1 today); a named gap with its end condition. Not a rule: the rule is foreign code (CLAUDE.md section 5)."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/5f0af06/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-forms/blob/5f0af06/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-starter/blob/ade1bbf/CHECKLIST.md
---

# Blinc boundary (known gap)

A state page, not a rule. The rule behind it is [foreign code](../rules/foreign-code.md) (`CLAUDE.md` section 5): foreign code is never forked or put into our registry as our own version; changes stay in wrappers and settings of our own crates. The page says where that leaves us today and when the gap ends; the sources below win over this page.

## The known gap

Blinc, the GUI framework under [fs-kernel-components](../repos/fs-kernel-components.md), is not on crates.io, and our registry must not carry a copy of it. So the crates that reach Blinc cannot be served from the registry, and the crates above them take them by git tag:

- [fs-kernel-forms](../repos/fs-kernel-forms.md) 0.22.1 (forms `main` 5f0af06): takes the component crates (`fs-components`, `fs-components-app`, `fs-components-widgets`, `fs-components-mf2`, `fs-components-fields`, `fs-components-commands`) by git tag `v0.16.1` of `fs-kernel-components`; the forms crates carry `publish = false` (checked on `fs-forms-run`, `-bind`, `-client`, `-exchange`, `-layout` and `-bin`), so no forms crate is in the registry.
- [fs-kernel-starter](../repos/fs-kernel-starter.md) (starter `main` ade1bbf, newest tag v0.15.8): takes `fs-settings`, `fs-components-words`, `fs-components-mf2`, `fs-components-commands` and the GPU crate's component dependency by the same tag `v0.16.1`; a four-name `[patch]` is still in its `Cargo.toml`.

## Status and end

- Accepted as a known gap; C4's weekly Blinc check watches it (follow upstream in a short rhythm, never stay on an old state: `CLAUDE.md` section 5).
- It ends when Blinc is published: the git-tag links are then replaced by registry pins and the `[patch]` goes. The cards are in the `CHECKLIST.md` of forms (`fs-forms-bind` to the registry once `fs-components-commands` comes from the registry) and of the starter ("Release pins": drop the `[patch]` and move to registry versions when forms and components are served).

Facts re-checked against `origin/main` on 24.12.2026.
