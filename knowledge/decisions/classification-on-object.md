---
type: Decision
title: "classification: AS2 tag links to SKOS concepts"
description: "The base Object gets a classification part: AS2 tag links to SKOS concepts, with scheme tables in their own module; CPC first; ISBN and GTIN are separate item identifiers."
status: draft
x-decided: 2026-12-21
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
---

# classification: AS2 tag links to SKOS concepts

- A classification is an AS2 `tag` link to a SKOS concept: `notation` is the code, `broader` is the hierarchy, `prefLabel` is shown as text objects.
- In fs-kernel-types the value is the typed link (scheme name plus notation), parsed once at the edge.
- Scheme tables live in their own module, built from the official UNSD CPC file (dated, digest kept). One CPC table is shared with the weather work.
- Fail closed: an unknown scheme is refused; a code of a known scheme whose table is missing is "unchecked".
- ISBN and GTIN are not classifications: they identify one item and stay separate identifiers. The basic type `gtin` already exists in fs-kernel-types.
- Status: a card; the joint advisor answer of 21.12.2026 is folded in. Nothing is built yet.

Written by the bundle owner (C6 worker) on 21.12.2026; Written with the help of an AI assistant (Claude).
