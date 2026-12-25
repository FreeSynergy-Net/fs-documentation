---
type: Pattern
title: "The registry pattern: one shape for every list of items"
description: "Every list of items in the core (components, engines, objects, modules, operators, formats, frontends, workflows) has the same shape: five words, a revision, an entry log and a write rule that is data."
status: draft
sources:
  - resource: "FreeSynergy-Net/fs-core-registry, README and crates/fs-core-registry"
---

# The registry pattern: one shape for every list of items

A new type of thing is a new list of this shape, never a new design. The code lives in one place, the repo `fs-core-registry` (layer 0, standard library only, no dependency).

## What an item is

An item has a type, a name, a version and the host that owns it. The host owns the item. The index only answers the question "who serves X".

## The five words

The same for every type:

1. **register**: a host adds an item under its key. A key that is empty or already taken is refused with a stable code.
2. **find**: look an item up by key, or list the keys.
3. **start / stop** (or load / unload): bring the item to life or end it. This word belongs to the host of each type, not to the registry crate.
4. **serve**: answer a call for the item. This word belongs to the connector's serve crate, not to the registry crate.
5. **view**: the live view. A reader gets the item together with a revision number and is told when it changes. A reader never stores a copy.

## Revision, entry log, write rule

1. **Revision.** Every change to a list raises the list's revision. A reader compares revisions instead of comparing contents.
2. **Entry log.** Every list keeps a log of who registered or removed what, and when. The log is bounded; the number of dropped entries is counted, so a reader can tell that the log is not complete.
3. **Write rule.** Who may write to a list is data of the list, not code. A rule is either "nobody" or "only these actors". A write by anyone else is refused and the list stays unchanged. The composition root, which fills the list when the program starts, registers without the rule (`register`); every runtime writer goes through the rule and is logged (`register_as`, `remove_as`).

## Live view

A part that needs an object owned by another part holds a view of it. The view follows the owner's updates in order. If it finds itself behind (it missed an update), it refuses to answer until it has caught up, rather than showing old data as current.

## The kind graph

Kinds of items form a graph with several parents and no cycles. The bounds (for example the greatest depth) are data of the graph. Queries (ancestors, descendants, "is under") are pure.

## Where it is used

Components, engines, objects, modules, operators, formats, frontends and workflows each have a list of this shape. Each type's list lives in the repo that hosts that type, for example `fs-core-module` for modules and `fs-core-engine` for engines.

## See also

- The repo `fs-core-registry`: `Registry`, `Keyed`, `Graph`, `Bounds`, `LiveView`, `ViewSet`, the write rule and the entry log.
- `fs-core-code`: the stable codes a refusal carries (a code with typed parameters, never a sentence).
