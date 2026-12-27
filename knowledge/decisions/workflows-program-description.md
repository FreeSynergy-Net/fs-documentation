---
type: Decision
title: "fs-workflows: a read-only program description"
description: "The program fs-workflows lists workflows and shows the steps of one as cards; it only reads."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-workflows
  - resource: https://github.com/FreeSynergy-Net/fs-module-workflow
---

# fs-workflows: a read-only program description

- `fs-workflows` is a description-only program over the workflow module; it reads and changes nothing.
- The `rows` list takes an empty scope; the step cards use the scope `workflow:<name>`.
- State (27.12.2026, checked at origin/main): the work is on `main` of `fs-workflows` and its history holds the releases 0.0.1 and 0.0.2; the earlier note about a red Windows CI job is not checked and not repeated.

Written by the bundle owner from the notes of the controller that built it, 14.12.2026; not yet checked against the code on origin.
