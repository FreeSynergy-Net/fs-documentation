---
type: Decision
title: "module_unit: one transaction for a module's writes"
description: "The host word module_unit writes several records of a module's kinds in one transaction, with read-guards; module_list_owned lists a person's records."
status: draft
sources:
  - resource: "FreeSynergy-Net/fs-core-object, crates/fs-core-object-host (bundle-17 71533087, not landed)"
---

# module_unit: one transaction for a module's writes

1. `module_unit` takes a list of writes (create, update, guard, guard-member) of kinds of one module and applies them in ONE transaction: all or nothing.
2. A guard names a record and the revision the caller read. It is checked inside the transaction before the first write; if the record moved, the whole unit is refused with `guard-failed`. A guard writes nothing.
3. A kind may have a unique value per owner; a taken value is refused as `value-taken` (the caller repeats the call).
4. `module_list_owned` lists the records of a kind that the calling person owns, in pages; the guard module reads its whole state this way before a decision.
5. State: pushed and green on the branch `unreviewed/c2-bundle-17` (71533087); landing waits for the registry. The guard glue and the message natives are built on it.

Written by the bundle owner with the help of an AI assistant (Claude).
