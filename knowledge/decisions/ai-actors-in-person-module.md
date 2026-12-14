---
type: Decision
title: "AI actors live in the person module as separate sections"
description: "A branch (not landed) adds AI actors to the person module: five holder-only commands and a settings record per AI, without secrets."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-person
---

# AI actors live in the person module as separate sections

- Crate `fs-person-ai` on a branch of `fs-module-person` (not landed).
- Five commands, for the holder only: `person.ai.create`, `.rename`, `.set-transport`, `.set-model`, `.set-role`. Each is human only and needs a second lock.
- The settings of an AI are their own record: holder, transport name, model key, role. They are data catalogs and hold no secrets.
- The people list marks an AI by the kind its own card states.
- AI lives in the person and group modules as separate sections.
- State: the first slice is being fixed after the advisor review (a holder check on change and create, a squash, tests); it is not landed and will land on person `next/0.7.0`.

Written by the bundle owner from the notes of the controller that built it, 14.12.2026; not yet checked against the code on origin.
