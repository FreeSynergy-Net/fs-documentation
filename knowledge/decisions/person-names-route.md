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
- State: person `next/0.7.0` carries the route and the narrowing; person 0.6.7 is on main, its tag is pending.

Written by the bundle owner from the notes of the controller that built it, 14.12.2026; not yet checked against the code on origin.
