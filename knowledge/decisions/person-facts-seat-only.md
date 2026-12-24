---
type: Decision
title: "person.facts is seat-only on 0.7.0"
description: "On the 0.7.0 line the command person.facts is answered only to module seats, with a typed answer, and fails closed until the starter attests module seats."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-person
---

# person.facts is seat-only on 0.7.0

- `person.facts` is `seat_only` on 0.7.0: only a module seat may call it.
- The answer is the typed `PersonFactsAnswer`. Supervised persons stay open until the seat rule is decided.
- It fails closed (refuses) until the starter attests module seats; that step is open.

State (24.12.2026): the decision is NOT met on `main` yet. In the 0.9.0 entry of the CHANGELOG `person.facts` answers ONLY the owner in person (not through a run); every other caller, the module seat `seat.group` included, is refused `forbidden` (403) until the seat and permit wiring of the next commits: the group module cannot call it yet.

Written by the bundle owner from the notes of the controller that built it, 14.12.2026; the State paragraph above was checked on 24.12.2026 against the CHANGELOG, the crate list and the tag v0.8.0 of `fs-module-person` at origin/main 9bef5ee; the rest was not re-checked.
