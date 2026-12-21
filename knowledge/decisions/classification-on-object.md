---
type: Decision
title: "classification: a list of scheme and code on the base Object"
description: "The base Object gets a classification part, a list of scheme and code; scheme names are data, CPC comes first; ISBN and GTIN are separate item identifiers."
status: draft
x-decided: 2026-12-21
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
---

# classification: a list of scheme and code on the base Object

- The part `classification` is a list of entries, each a scheme and a code. Scheme names are data, not code.
- The first scheme is CPC (the product classification).
- ISBN and GTIN are not classifications: they identify one item and stay separate identifiers. The basic type `gtin` already exists in fs-kernel-types (the changelog names it).
- Status: a card; the two advisors were asked. Nothing is built yet.

Written by the bundle owner (C6 worker) on 21.12.2026 from the cut and the checklist named in the sources; Written with the help of an AI assistant (Claude).
