---
type: Pattern
title: "Trunk and branches: one root contract in the core, one branch repo per real family"
description: "The core is the trunk. Every object family has its root contract in the core as fs-core-<family>; each real family is its own branch repo that implements it. A branch never defines a contract of its family, and the root node answers away, fail-closed."
status: draft
sources:
  - resource: "user decision 29.12.2026 (names fs-core-os, fs-core-connections, fs-core-operator)"
---

# Trunk and branches

The picture: the core is the **trunk**. Everything that other parts must agree on sits in it. Each family of things (an operating system, a connection, an operator, an object) is a **branch**: its own repo that grows out of the trunk.

## The rule

1. **The root contract lives in the core.** Every object family has one root contract in the core, named `fs-core-<family>`.
2. **Every real family is its own branch repo.** It implements the root contract of its family and nothing else defines that family's shape.
3. **A branch never defines a contract of its family.** If a branch needs a new word, the word is added to the root contract in the core first; the branch then implements it.
4. **The root node answers "away", fail-closed.** Asked for something no real branch serves, the root answers that the thing is away. It never guesses and never answers "yes" by default.

## The names

1. `fs-core-os`: the root contract of the operating-system family (before: `fs-os-root`, with the contract crate `fs-os-contract`). The real families (Linux and the others) are branch repos that implement it.
2. `fs-core-connections`: the root contract of the connection family. It is plural (user, 29.12.2026). Before: `fs-connection-root`.
3. `fs-core-operator`: the root contract of the operator family. Before: `fs-operator`.
4. The object family: the REPO is `fs-core-object` (kinds, the host, the kit). Its root contract CRATE is `fs-object` today; renaming that crate to `fs-core-object` is still an open question for the user (now or at 0.11), so this page does not state it as decided.

Plural and singular follow one rule: **modules are plural, objects are singular**.

Whether the other trunk names (`fs-core-os`, `fs-core-operator`) also become plural is still open with the user.

## Why

1. A contract in one place cannot drift: two branches cannot each invent a slightly different version of the same word.
2. A branch can be replaced or removed without touching the trunk or its sister branches.
3. Fail-closed at the root means a family without a branch is visibly "away", not silently half-working.

## Related

1. [Registry pattern](registry-pattern.md): a different thing. It is about lists of items; this page is about contracts. A branch implements the root contract in its own repo; nothing registers it, and there is no registry layer of trunk and branches.
