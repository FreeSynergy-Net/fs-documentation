---
okf_version: "0.3"
title: FreeSynergy knowledge bundle
description: What sessions (people and AI) need to know about FreeSynergy, one page per concept. Rules stay in CLAUDE.md, CLAUDE-2-design.md and CLAUDE-3-process.md; this bundle points to them.
license: MIT OR Apache-2.0
---

# FreeSynergy knowledge bundle

One page per concept (OKF v0.3). Authored pages are written by the session that receives a decision. Generated pages are produced from origin by `okf-generate` and never edited by hand. The list of types and folders is in [types.md](types.md); the history is in [log.md](log.md).

Provenance (`generated: {by, at}` and the `by` of a check line) names a process or a role, never a session: for example `process:okf-pointer-check` or `claude-sonnet-5-5 (repo page writer)`. The generator and a hand-written page both follow this.

State: first seed (14.12.2026). Only the folders below exist so far; the others are created with their first page.

- [concepts/](concepts/model-definitions.md) — the user's definitions of object, module, program, gate and workflow (authored; today one page).
- [patterns/](patterns/registry-pattern.md) — the registry pattern: one shape for every list of items; [trunk and branches](patterns/trunk-and-branches.md): the root contract of each family in the core, one branch repo per real family (authored; two pages).
- [rules/](rules/index.md) — pointers to the sections of the three rule files (authored).
- [roles/](roles/index.md) — the six session roles (authored).
- [playbooks/](playbooks/index.md) — how to do one task (authored).
- [decisions/](decisions/index.md) — what was decided, in our words (authored).
- [terms/](terms/index.md) — glossary pages, such as the 0.7.0 rename map (generated).
- [references/](references/blinc-boundary.md) — state pages and outside sources (authored; today one page, the Blinc boundary).
- [repos/](repos/index.md) — Repo pages, generated from origin (capture pilot, workflow family, starter, datatype modules).
