---
type: Decision
title: "AI actors live in the person module as separate sections"
description: "In the tag v0.8.0 the person module adds AI actors to the person module: five holder-only commands and a settings record per AI, without secrets."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-person
---

# AI actors live in the person module as separate sections

- Crate `fs-person-ai` in `fs-module-person`, on `next/0.7.0` (head 7b6bdeac, no tag yet).
- Five commands, for the holder only: `person.ai.create`, `.rename`, `.set-transport`, `.set-model`, `.set-role`. Each is human only and needs a second lock.
- The settings of an AI are their own record: holder, transport name, model key, role. They are data catalogs and hold no secrets.
- The people list marks an AI by the kind its own card states.
- AI lives in the person and group modules as separate sections.
- State (14.12.2026): `me.create` takes an optional `name` and makes the first profile of "me"; the module forms `ai-settings@1.0.0` and `ai-choices@1.0.0` are shown for one AI actor (holder-only commands); the shared facts text sits in one place. Not landed yet: a layout key per command in fs-kernel-forms.

State (24.12.2026): the crate `fs-person-ai` and the five commands are on `main` and in the tag `v0.8.0` of `fs-module-person` (CHANGELOG 0.7.0 and 0.8.0 entries; workspace 0.9.0 on main), no longer on `next/0.7.0`.

Written by the bundle owner from the notes of the controller that built it, 14.12.2026; the State paragraph below was checked on 24.12.2026 against the CHANGELOG, the crate list and the tag v0.8.0 of `fs-module-person` at origin/main 9bef5ee; the rest was not re-checked.
