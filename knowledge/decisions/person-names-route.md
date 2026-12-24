---
type: Decision
title: "Person names: a read-only route for display name and agent mark"
description: "The module person serves the route people.names.get / people.names.find: display name and (for get) an agent mark, nothing else."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-person
---

# Person names: a read-only route for display name and agent mark

- Commands `people.names.get` and `people.names.find` (interfaces 0.6.19; person 0.6.7 on main, merged forward on `next/0.7.0`).
- Read only. The answer is the display name and, for `get`, the agent mark: yes, no or unknown. Unknown is never treated as a human. Never facts, supervision, contacts or notes.
- On the wire: one `key=value` per line, parsed by the shared parser in `fs-person-directory` (module names).
- Who may ask: on 0.6.x the same operating-system user is the owner person, so the installed group service passes as the owner. On 0.7.0 the names are served to the owner, to the module seats listed in the seats file of the module, and to a run only if its permit profile lists them.
- State: the route is on main and in the tag v0.8.0 (see the State paragraph below).

State (24.12.2026): the route `people.names.get` and `people.names.find` is in the tag `v0.8.0` (CHANGELOG 0.7.0 entry). On `main` (0.9.0) both are natives over the projection `names` and answer ONLY the owner in person; every other caller, the module seat `seat.group` included, is refused `forbidden` (403) until the seat and permit wiring of the next commits. The line about module seats in the seats file above is not met yet.

Written by the bundle owner from the notes of the controller that built it, 14.12.2026; the State paragraph above was checked on 24.12.2026 against the CHANGELOG, the crate list and the tag v0.8.0 of `fs-module-person` at origin/main 9bef5ee; the rest was not re-checked.
