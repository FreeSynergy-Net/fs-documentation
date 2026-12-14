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
- Work is on the branch `unreviewed/workflows-program-0` of `fs-workflows`.
- State: the branch has the advisors' yes but is not landed; its Windows CI job is red because of a defect of a tool generator (a card is open).

Written by the bundle owner from the notes of the controller that built it, 14.12.2026; not yet checked against the code on origin.
