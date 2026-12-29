---
type: Decision
title: "Trunk and branch names: the root contract of each family is fs-core-<family>"
description: "The renames that follow the trunk and branches rule, and what is still open."
status: draft
sources:
  - resource: "user decision 29.12.2026 (names fs-core-os, fs-core-connections, fs-core-operators, fs-core-objects)"
---

# Trunk and branch names: the root contract of each family is fs-core-<family>

See the pattern page [Trunk and branches](../patterns/trunk-and-branches.md) for the rule.

1. `fs-os-root` (with its contract crate `fs-os-contract`) becomes `fs-core-os`. The crate `fs-core-os` is on main of its repo (29.12.2026); not tagged yet.
2. `fs-connection-root` becomes `fs-core-connections` (plural, user, 29.12.2026). This overturns the ruling of 28.12.2026 that there is no `fs-core-connection`. The old connector crate is retired (`publish = false`).
3. `fs-operator` becomes `fs-core-operators` (plural, user, 29.12.2026).
4. The object family becomes `fs-core-objects` (plural, user, 29.12.2026: all plural). Today the repo is `fs-core-object` and its root contract crate is `fs-object`; see [One name for repo, crate and object](one-name-repo-crate-object.md).
5. The trunk names are plural: `fs-core-connections`, `fs-core-operators`, `fs-core-objects`. Only whether `fs-core-os` also becomes plural is still open with the user.
6. The GitHub renames of the repos were done by the user on 29.12.2026 with one script; the old repos `fs-os-rpm`, `fs-os-deb`, `fs-os-targz` and `fs-core-connector` are to be retired (a user step).
7. A rename is one breaking release; every consumer moves in the same wave (see [Rename run](rename-run.md)).

Written by the bundle owner with the help of an AI assistant (Claude).
