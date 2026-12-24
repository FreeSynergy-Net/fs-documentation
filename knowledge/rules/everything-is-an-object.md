---
type: Rule
title: "Everything is an object"
description: "Everything we build is an object; special needs are an extension, never an if/else branch; the same object is reused everywhere."
status: stable
sources:
  - resource: "CLAUDE-2-design.md#2"
  - resource: "ideas/PLAN-2026-12-21.md section 1 point 9 (internal, not linked)"
x-claude-md-section: "CLAUDE-2-design.md section 2"
verified:
  - {by: "process:c8-okf-pointer-check", at: "2026-12-24T14:30:00Z"}
---

# Everything is an object

We build something unique, not normal software: everything we build is an object on its own (a column is a column, a CPC class is an object, a task is an object). It stays a plain object while it is like all the others. If it needs something special it gets an EXTENSION (`extends`), never an if/else branch. The same object is reused everywhere so objects work together; example: the task serves planning, the build workflow and the AI actors.

Sources: `CLAUDE-2-design.md` section 2, rules 2 to 4 (see [Design rules](design-rules.md)) and `ideas/PLAN-2026-12-21.md` section 1 point 9 (internal, not linked). Related: [Typed parameters](typed-parameters.md), [Object, value, variant or profile?](object-value-variant-profile.md).

Written by the bundle owner with the help of an AI assistant (Claude).
