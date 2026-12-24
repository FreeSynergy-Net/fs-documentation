---
type: Concept
title: "Object, module, program, gate, workflow: the definitions"
description: "The user's own definitions of the building blocks, in his words first and a plain restatement after each: object, module, program, the direction top to down, operator as gate, workflow as bus, no tools and no libraries in the end."
status: stable
sources:
  - resource: "the user's own words of 24.12.2026, relayed by the strategy session"
verified:
  - {by: "process:c8-quotes-checked-by-advisor1", at: "2026-12-24T15:00:00Z"}
---

# Object, module, program, gate, workflow: the definitions

These are the definitions of the user (24.12.2026). His sentences are quoted first; the restatement under each is ours and the quote wins if they differ. The rules that follow from them stand in [design rules](../rules/design-rules.md); this page holds the words, not the rules.

## The words of the user

> "An OBJECT is weights, physical values (liter, length), datatypes, coordinates, picture: the module uses objects to work with them. A bundle of objects, or objects that extend their functions, is a MODULE. A bundle of modules is a PROGRAM. Objects have NO own process, but they have data you can store. Modules, objects, kernel go always from TOP to DOWN, always. OPERATORS are always a GATE. WORKFLOWS are the BUS that transports information to a UPPER position."

On tools and libraries (the same day):

> "in the end there are no tools ... the libraries should vanish too, and the OBJECTS are the next smaller version of the modules ... it makes no sense to have only libraries, you cannot use them automatically: either it is part of a module, the kernel, or something else ... step by step we put them into the modules."

> "our modules are the tools"

## 1. Object
An object is a thing a module works with: a weight, a physical value (liter, length), a datatype, a coordinate, a picture. It has no process of its own, but it has data that can be stored. It is the next smaller unit after a module. Code that an object kind needs (a checker, an operator kind) runs inside the process of whoever uses it: the kernel or the module that owns the kind.

## 2. Module
A module is a bundle of objects, or objects that extend their functions (the user's words; whose functions is left open). A module has its own process and is installed on its own.

## 3. Program
A program is a bundle of modules. A program has zero code of its own: it is only descriptions, manifest, texts, icons, sample data and packaging (see [programs have zero own code](../rules/programs-zero-code.md)).

## 4. The direction: top to down, always
Modules, objects and the kernel always go from top to down. Code dependencies point down only: the kernel depends on nothing above it, an object kind on the kernel, a module on the kernel and on object kinds, a program on modules only by description.

## 5. Operator = gate
An operator is always a gate. As relayed by the strategy session in the user's words, a gate is a fixed position on one level (neither upper nor lower): the information goes in and then changes (transform), is stored for a short time (aggregate), is destroyed, or goes further; in every case something goes in and something, or nothing, comes out. The user decided that all five kinds stay operators: Filter, Router, Distributor, Transformer, Aggregator. A gate is not only "yes or no".

## 6. Workflow = the bus
A workflow is the bus that carries information to an upper position. Information goes up only through workflows (and the events that start them), never through a code dependency or a callback into an upper layer. An operator is the station on one level; the workflow carries between levels.

## 7. No tools, no libraries in the end
Modules are the tools. A library is an interim place only: it names its future home (the kernel, the frame all programs share, or a named module) and moves there step by step with its users, and it retires at a count of 0. A new library is not started without a named home.

## Where this is used
- [Design rules](../rules/design-rules.md): the rules that follow, in `CLAUDE-2-design.md`.
- [Programs have zero own code](../rules/programs-zero-code.md).
- The object store and host: [fs-kernel-objects](../repos/fs-kernel-objects.md), [fs-kernel-object-host](../repos/fs-kernel-object-host.md).
