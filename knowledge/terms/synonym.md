---
type: Term
title: "Synonym"
description: "A short form of a name that means exactly the same as the full word; kept as data in one shared catalog, normalised to the full name on save."
status: stable
sources:
  - resource: "user rule 21.12.2026"
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
verified:
  - {by: "process:c8-okf-checked-at-origin", at: "2026-12-24T16:00:00Z"}
---

# Synonym

A synonym is a short form (`elem`) of a full name (`element`) with exactly the same meaning. The full word is the real name; people and AIs may type the synonym.

Status 24.12.2026: released in `fs-kernel-types` (the changelog entry of 0.1.20; the tag `v0.1.21` contains it). The shape below is what the catalog does; the readers (forms description key, command words, the reference language) are not wired to it yet:

- Synonyms are data in ONE shared catalog, `data/synonyms.toml` in `fs-kernel-types`, one table per name kind: field, command, kind. No per-field serde alias in code.
- The catalog is read through a `Synonyms` object handed to the readers.
- On save and on show the full name is written: it is normalised once, at the edge.
- A synonym that points to two names in one kind is refused (the load fails closed; `SynonymProblem::TwoNames`), and so are two forms that differ only by case. The same short form may mean different things in two kinds.

The rule page is [Names are full words, short forms are synonyms](../rules/synonyms.md). Written by the bundle owner with the help of an AI assistant (Claude).
