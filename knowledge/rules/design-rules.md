---
type: Rule
title: "Design rules"
description: "The 15 design rules and the six sections they sit in: Rust first, pattern and trait and objects, define once and data not code, contract first with no shims, our tools only, extraction by responsibility."
status: stable
sources:
  - resource: "CLAUDE-2-design.md#1"
x-claude-md-section: "CLAUDE-2-design.md section 1 to 6"
verified:
  - {by: "process:c8-okf-pointer-check", at: "2026-12-24T14:30:00Z"}
---

# Design rules

The 15 rules, by their number in `CLAUDE-2-design.md` (titles only; the text is there and never copied here):

1. Section 1, Rust first; reuse; standards (rules without a number: Rust, reuse first, one standard one module, one person is one person, ActivityStreams inside, Scaffold-modules-Forms-components, decent right away, packages explain themselves, Windows and WASM stay in sight).
2. Section 2, Pattern, trait, objects: rule 1 pattern first; 2 objects instead of growing match chains; 3 logic lives in the object, differences by extends; 4 a new kind, never a new invention; 5 always the trait first; 6 main crates first; 7 never hand out primitives.
3. Section 3, Define once, data not code: rule 8 define once, refer everywhere; 9 icons never in code; 10 nothing hard-coded; 11 stages and levels are profiles; 12 refactor when you touch.
4. Section 4, Contract first, no shims: rule 13 a shape decided to be replaced is replaced, not wrapped (with the one migration facet exception); 14 the rules are tests; 15 every action is a workflow.
5. Section 5, Our tools only; small tools (no page of its own yet).
6. Section 6, Extraction by responsibility (no page of its own yet).

The words these rules rest on (object, module, program, gate, workflow) are in [the definitions](../concepts/model-definitions.md), in the user's own sentences.

The rules themselves stand only in `CLAUDE-2-design.md` sections 1 to 6. This page is a pointer and never a copy; if they ever differ, `CLAUDE-2-design.md` is right.
