---
type: Rule
title: "Typed parameters: target accepts every kind that extends it"
description: "A target = kind parameter takes any object whose kind extends it, by one is-a check on the extends chain at the edge; never == on kind names. Not yet in place."
status: draft
sources:
  - resource: "ideas/PLAN-2026-12-21.md section 1 point 10 (internal, not linked)"
---

# Typed parameters: target accepts every kind that extends it

**Not yet in place** (no card for it was found in the `CHECKLIST.md` of `fs-tool-release` on 24.12.2026: the decision is the source). Today the edge has no is-a check: `rebind` and `record_commands` compare target names with `==`.

The rule (user decision 21.12.2026): a command parameter or reference field with `target = <kind>` accepts any object whose kind EXTENDS that kind. One is-a check on the resolved `extends` chain, at the edge, decides it. Kind names are never compared with `==`. This is the typed side of [Everything is an object](everything-is-an-object.md) and of the extends rule in [Design rules](design-rules.md) (section 7a.3, 7a.4).

Source: `ideas/PLAN-2026-12-21.md` section 1 point 10 (internal, not linked) (the decision of the user).

Written by the bundle owner with the help of an AI assistant (Claude).
