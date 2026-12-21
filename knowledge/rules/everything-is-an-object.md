---
type: Rule
title: "Everything is an object"
description: "Everything we build is an object; special needs are an extension, never an if/else branch; the same object is reused everywhere."
status: draft
sources:
  - resource: "CLAUDE.md#7a"
  - resource: "ideas/PLAN-2026-12-21.md section 1 point 9 (internal, not linked)"
x-claude-md-section: "none (user decision 21.12.2026)"
---

# Everything is an object

We build something unique, not normal software: everything we build is an object on its own (a column is a column, a CPC class is an object, a task is an object). It stays a plain object while it is like all the others. If it needs something special it gets an EXTENSION (`extends`), never an if/else branch. The same object is reused everywhere so objects work together; example: the task serves planning, the build workflow and the AI actors.

Sources: `CLAUDE.md` section 7a.2 to 7a.4 (see [Design rules](design-rules.md)) and `ideas/PLAN-2026-12-21.md` section 1 point 9 (internal, not linked). Related: [Typed parameters](typed-parameters.md), [Object, value, variant or profile?](object-value-variant-profile.md).

Written by the bundle owner with the help of an AI assistant (Claude).
