---
type: Reference
title: Bundle layout and page types
description: Which folder of the knowledge bundle holds which page type, and whether its pages are authored or generated.
status: stable
sources:
  - resource: https://github.com/open-knowledge-format/open-knowledge-format
---

# Bundle layout and page types

Each folder holds pages of one `type`. Authored pages are written by people or AI sessions and reviewed. Generated pages are produced from the published repos and are never edited by hand.

| folder | `type` | authored / generated |
|---|---|---|
| `rules/` | Rule | authored pointer to a section of the project rules file |
| `decisions/` | Decision (`x-decided` date; the decision in our words; no internal question numbers) | authored |
| `patterns/` | Pattern (the catalog of `conventions/coding.md` section 2) | authored |
| `playbooks/` | Playbook (how to do one task) | authored |
| `references/` | Reference (ADR, cut, external spec) | authored |
| `repos/` | Repo | generated |
| `modules/`, `libraries/`, `programs/`, `components/` | Module, Library, Program, Component | generated (plus an authored notes section) |
| `workflows/` | Workflow | generated |
| `terms/` | Term (glossary and rename map) | generated |
| `roles/` | Role (strategy, controller, advisor, worker, reviewer, helper) | authored |
| `cuts/` | Cut (public summary and status of a cut) | authored |
| `standards/` | Standard (an interface or contract crate; one type for all) | authored |
| `forms/` | Form | authored |

## Required frontmatter

- All pages: `type`.
- Authored pages: `title`, `description`, `status`, `sources`.
- Generated pages: `generated` (`by`, `at`).
- `verified` is added once a check against the published repo is done.
- A replaced page becomes `status: deprecated` with `superseded_by`; it is never deleted.
- Code-bound pages set `resource` to the repo URL and path.
