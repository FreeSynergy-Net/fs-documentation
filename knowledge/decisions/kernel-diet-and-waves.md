---
type: Decision
title: "Kernel diet and the three waves: the kernel is mechanism only"
description: "The kernel keeps mechanism and the few general contracts; policy is data; domain code moves to its family. Three waves (kernel, format, display) go first; the type roots move in their own breaking release after them."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
---

# Kernel diet and the three waves: the kernel is mechanism only

State: decided in principle on 24.12.2026; the moves are not done. Nothing on this page has been released yet unless a CHANGELOG linked above says so.

## The rule

- The kernel is mechanism only. Policy is data. Domain code lives with its owner.
- The kernel keeps (a) mechanism: the door and its link, OS access, the registry and graph types, signing verification, the two composition roots (one for programs, one for services), the core value types; and (b) the few general contracts that many modules speak: the module contract, the object contract, the catalog contract, the format declaration, actor kinds, the decision operator, the storage port, the connection-kind base.
- A contract with only one to four users goes to its family. Reusable code with no kernel role may sit in a `fs-lib-<family>` repository, but only as an interim place: a library always names its future home (the kernel, the scaffold or a module), as design rule section 1 says. The runtime of programs and modules (forms, components, object host) is the module and program side, not the kernel.
- The closed security sets of the door (the seat kinds) stay sealed Rust. They are not data.

## The three waves

1. **Kernel wave:** the door, who is asking (a sealed caller), who may register (installed, verified packages, at install time only), OS access as one root with one object per family (Linux is the first), and rights that only narrow.
2. **Format wave:** one format base object; a format's own signed package is the truth of its declaration; the pilot is the AppStream format.
3. **Display wave:** the rule is that the display never writes, and this wave makes it true: an action is handed to a workflow starter. The display library and the components library take the names `fs-lib-display` and `fs-lib-components` at their next breaking releases.

The same shape appears in all three: a thing that can grow registers by name, what it gives is data from its signed package, and code (a drawer, an OS family, a parser) is compiled in at one composition root and never loaded at run time. There is one top object per category, never one merged graph.

## What comes after the waves

- The type roots: only the top objects stay in the kernel types (Object, the package kinds, and the small mechanism core the door judges). Concrete values (e-mail, phone, postal address and the like) become children in the format family or their own family. Date-time and language tag sit inside released contracts and move in the next breaking release of the interfaces family. The media type is not a moving value: it stays a permanent kernel type, because the door judges it when a blob is created. The moves are one breaking release after the three waves, with all consumers moving in the same wave and no shim.
- Until then, a stop rule: no new value type goes into the kernel types.
- The kernel interfaces repository empties by these moves.
- The machine-facts program will be called `fs-system`, not `fs-kernel`; the kernel keeps its name for the mechanism layer.

## Why

The kernel was too big and mixed mechanism, general contracts, reusable code and domain code. A smaller kernel is easier to review, and every moved piece has an owner who can change it.

Source: internal working papers (not public).

Written by the bundle owner with the help of an AI assistant (Claude).
