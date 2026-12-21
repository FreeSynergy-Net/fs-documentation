---
type: Rule
title: "Names are full words, short forms are synonyms"
description: "The real name is always the full word; short forms are synonyms kept as data in one shared catalog; only our names are case-insensitive, values never."
status: draft
sources:
  - resource: "user rule 21.12.2026"
  - resource: "fs-kernel-types branch unreviewed/synonyms-1 (planned, in review, not landed)"
x-claude-md-section: "none (user rule 21.12.2026)"
---

# Names are full words, short forms are synonyms

The real name is always the full word (`element`): stored, shown and documented. Short forms (`elem`) are [synonyms](../terms/synonym.md) with exactly the same meaning; people and AIs may type them.

- **Case:** only our names are case-insensitive (Unicode case folding; one canonical spelling is stored and shown; two names that differ only by case are refused). Values stay case-sensitive, always. Foreign standards (HTTP, file names, URLs, anything a standard dictates) are untouched.
- **Allow-list:** a short form that is a standard stays: `lang` (HTML lang, BCP 47), `dir`, `info`, `len`, `iter`, `vec`, `err`, `args`, `src`, `repo` (our fixed technical term, CLAUDE.md section 9), `id`, `url`, `uri`.
- **From now on:** whatever we write uses the long words; existing short forms are replaced when we touch them (no mass replace); short forms stay usable as synonyms so people can type lazily.
- **First replacements planned:** `elem` to `element`, `scope-from` to `scopeFrom`, `tx` to `transaction` (channel ends `tx`/`rx` to `sender`/`receiver`), `params` (our `[[commands.params]]` table) to `parameters`.

The implementation (planned, in review, not released) is the `Synonyms` catalog in `fs-kernel-types`, branch `unreviewed/synonyms-1`. Nothing here claims it is landed. Written by the bundle owner with the help of an AI assistant (Claude).
