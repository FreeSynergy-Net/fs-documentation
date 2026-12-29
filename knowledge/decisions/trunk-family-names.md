---
type: Decision
title: "Trunk and branch names: the root contract of each family is fs-core-<family>"
description: "The renames that follow the trunk and branches rule, and what is still open."
status: draft
sources:
  - resource: "user decision 29.12.2026 (names fs-core-os, fs-core-connections, fs-core-operator)"
---

# Trunk and branch names: the root contract of each family is fs-core-<family>

See the pattern page [Trunk and branches](../patterns/trunk-and-branches.md) for the rule.

1. `fs-os-root` (with its contract crate `fs-os-contract`) becomes `fs-core-os`.
2. `fs-connection-root` becomes `fs-core-connections` (plural, user, 29.12.2026).
3. `fs-operator` becomes `fs-core-operator`.
4. The object family repo is `fs-core-object`; its root contract crate is `fs-object` today. Renaming that crate is open with the user (now or at 0.11).
5. Modules are plural, objects are singular. Whether `fs-core-os` and `fs-core-operator` also become plural is open with the user.
6. A rename is one breaking release; every consumer moves in the same wave (see [Rename run](rename-run.md)).

Written by the bundle owner with the help of an AI assistant (Claude).
