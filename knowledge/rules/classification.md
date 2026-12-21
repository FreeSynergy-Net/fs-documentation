---
type: Rule
title: "Classification"
description: "Standard codes on everything; CPC classes are objects in their own scheme-table module; ISBN and GTIN are separate item codes; a kind maps to its class by a profile."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/CHECKLIST.md
x-claude-md-section: "none (user decision 21.12.2026)"
---

# Classification

Standard codes are on everything offered, found or counted. CPC classes are objects (code, name text, parent class) in their own scheme-table module. Identifiers such as ISBN or GTIN are separate codes of ONE exact item, not classification entries. A kind like Software maps to its class by a profile.

The decision is [classification on the object](../decisions/classification-on-object.md). Sources: C1's classification card in the `fs-tool-release` `CHECKLIST.md`; `ideas/CUT-read-sheet.md` notes and `ideas/LOOKUP-cpc-classes.md` (internal, not linked).

Written by the bundle owner with the help of an AI assistant (Claude).
