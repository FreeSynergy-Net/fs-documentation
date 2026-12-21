---
type: Term
title: "Synonym"
description: "A short form of a name that means exactly the same as the full word; kept as data in one shared catalog, normalised to the full name on save."
status: draft
sources:
  - resource: "user rule 21.12.2026"
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
x-claude-md-section: "none (user rule 21.12.2026)"
---

# Synonym

A synonym is a short form (`elem`) of a full name (`element`) with exactly the same meaning. The full word is the real name; people and AIs may type the synonym.

Status 21.12.2026: on `main` of `fs-kernel-types` since 21.12.2026, unreleased (in no tag yet). The shape below is what the catalog does:

- Synonyms are data in ONE shared catalog, `data/synonyms.toml` in `fs-kernel-types`, one table per name kind: field, command, kind. No per-field serde alias in code.
- The catalog is read through a `Synonyms` object handed to the readers.
- On save and on show the full name is written: it is normalised once, at the edge.
- A synonym that points to two names in one kind is refused (the load fails closed). The same short form may mean different things in two kinds.

The rule page is [Names are full words, short forms are synonyms](../rules/synonyms.md). Written by the bundle owner with the help of an AI assistant (Claude).
