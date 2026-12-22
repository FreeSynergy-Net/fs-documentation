---
type: Decision
title: "Module kit: every module behind the one module trait; owner, me and settings through the kernel"
description: "A module is a kind of the one standard Parts, served behind the door; shared kit objects give the defaults; the owner client and the settings client move into the kernel."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-rpc/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/main/CHANGELOG.md
---

# Module kit: every module behind the one module trait; owner, me and settings through the kernel

- Every module implements the one module trait (`ModuleRead` and `ModuleCore`) or extends another module. A module is a kind of the standard `Parts`, served by `Handled` behind the door (`Guarded`). The kit adds no second base.
- Kit objects give the default behaviour. A module states only its difference.
- Rights stay a strategy that the door asks. `OwnerOnly` is the answer object a module returns from `ModuleRead::rules()`. It enforces nothing and can never turn a refusal into an allow.
- The owner client (who "me" is) moves into the kernel, next to the service shell (`fs-kernel-owner`). The person module stays the one server that answers it.
- The shell takes the owner itself, so a module's `main` needs no owner argument.
- The settings client and the server skeleton are published by the kernel as `fs-kernel-settings-rpc`. The module keeps its store and its own rules.
- A file that extends a kit object names its pattern and its parent in its header.
- Six modules without the module trait (vault, guard, message, build, place, text) get it, or a sheet declaration, in a later step.

Sources: `ideas/CUT-module-kit.md` (part 1) and `ideas/CUT-module-kit-owner-settings.md` (part 2); both internal cuts, not linked.

Written by the bundle owner with the help of an AI assistant (Claude).
