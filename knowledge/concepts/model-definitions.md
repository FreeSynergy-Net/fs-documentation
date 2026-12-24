---
type: Concept
title: "Object, module, program, gate, workflow: the definitions"
description: "The user's own definitions of the building blocks, in his words first and a plain restatement after each: object, module, program, the direction top to down, operator as gate, workflow as bus, no tools and no libraries in the end."
status: stable
sources:
  - resource: "the user's own words of 24.12.2026, relayed by the strategy session"
verified:
  - {by: "process:c8-quotes-checked-by-advisor1", at: "2026-12-24T14:17:43Z"}
---

# Object, module, program, gate, workflow: the definitions

These are the definitions of the user (24.12.2026). His sentences are quoted first; the restatement under each is ours and the quote wins if they differ. The rules that follow from them stand in [design rules](../rules/design-rules.md); this page holds the words, not the rules.

## The words of the user

> "An OBJECT is weights, physical values (liter, length), datatypes, coordinates, picture: the module uses objects to work with them. A bundle of objects, or objects that extend their functions, is a MODULE. A bundle of modules is a PROGRAM. Objects have NO own process, but they have data you can store. Modules, objects, kernel go always from TOP to DOWN, always. OPERATORS are always a GATE. WORKFLOWS are the BUS that transports information to a UPPER position."

On tools and libraries (the same day):

> "in the end there are no tools ... the libraries should vanish too, and the OBJECTS are the next smaller version of the modules ... it makes no sense to have only libraries, you cannot use them automatically: either it is part of a module, the kernel, or something else ... step by step we put them into the modules."

> "our modules are the tools"

On modules, contracts and commands (his answers of 24.12.2026):

> "modules can have other modules - that was a lack of information and I didn't know how to name it. Now we name it OBJECTS. Objects can share the information, so we can use them in both or more modules. A person is an object that can be stored in the module; in the module you can save the address too (place object)."

> "that was a lack of names too; now we know how they communicate. The CONTRACT is the OBJECT."

> "no values - the commands are text, they get interpreted by the modules, the operators, the kernel etc. I correct myself: everything should be an object that holds data."

## 1. Object
An object is a thing a module works with: a weight, a physical value (liter, length), a datatype, a coordinate, a picture. It has no process of its own, but it has data that can be stored. It is the next smaller unit after a module. Code that an object kind needs (a checker, an operator kind) runs inside the process of whoever uses it: the kernel or the module that owns the kind.

## 2. Module
A module is a bundle of objects, or objects that extend their functions (the user's words; whose functions is left open). A module has its own process and is installed on its own. A module contains and shares objects, never other modules. One object kind (a person, a place) can be stored in several modules.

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

## 8. Contract
Modules talk to each other through a contract, and the contract is itself an object.

## 9. Command
A command is text; the modules, the operators and the kernel interpret it. Everything is an object that holds data.

## The word "tool"
On 18.11.2026 "our own tools" meant our own programs for working (a code editor and the like). Today "no tools" means there are no `fs-tool-*` repositories: modules are the tools. Read the word in that sense once and it does not flip.

## Derived, not his words
Everything above this line is the user's definition. The lines below are what follows from it and from today's rulings, written so that nothing the definition leaves open is read differently by two people. They are ours and the user's words win if they differ.

1. Kernel: the small compiled floor at the bottom: the door with its guard step, the floor of types and names, the OS contract and the object host. It depends on nothing above it.
2. Scaffold: the shared frame every program and module is drawn and started in (the starter, the display, the forms runtime, the components). It sits beside the kernel, below the modules, and is used without being named.
3. Frontend: a description (forms, layout, choice of theme) over components, like a program; it has no code.
4. Component: scaffold code that shows one kind of form part.
5. Engine: the drawing backend under the scaffold behind the host bridge, exchangeable; contracts name no engine type.
6. Theme, icon set, sound, font: data sets stacked by the person's choice; no code.
7. Format: a module of the format family (reads and writes one file format, installable, pluggable); the shape of its description and its filter is an object kind in the kernel and the filter is data.
8. Service, daemon, a program without a window: the process of a module is its service; a "server program" is a program whose modules run without a window; there is no third kind.
9. State: lasting state is objects in the owning module's store (the database); short-lived state (a session, an aggregate held for a moment) lives in the module's process and is never the truth.
10. Talking to the outside (network, files, other servers, AI providers): only modules do it, through connection modules and the door; the code of an object kind does no input or output; a program never does.
11. How an object gets its checker: the code of a kind is signed and ships with the kernel (floor kinds) or with its owning module; the host registers it at install from the signed catalog, and an object of a kind with no installed checker is refused on write.
12. Actors (persons, AIs, bots): not a layer; they act at the door and the guards decide per actor; an AI is its own marked actor, never acting in a person's name.
13. Data ownership: a kind has one definer (the kernel for floor kinds, otherwise one module that publishes the kind's pure code); an object belongs to the module whose store holds it, so a person or a place can be stored in several modules. Guards bind to the kind, so they apply wherever the object is stored.
14. Events: an event is what starts a workflow (a change of an object, a time, an outside signal); it names its actor and carries data, never rights.

## Where this is used
- [Design rules](../rules/design-rules.md): the rules that follow, in `CLAUDE-2-design.md`.
- [Programs have zero own code](../rules/programs-zero-code.md).
- The object store and host: [fs-kernel-objects](../repos/fs-kernel-objects.md), [fs-kernel-object-host](../repos/fs-kernel-object-host.md).
