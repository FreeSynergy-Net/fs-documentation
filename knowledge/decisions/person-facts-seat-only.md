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

Written by the bundle owner from the notes of the controller that built it, 14.12.2026; not yet checked against the code on origin.
