# Types and folders

Data, not code: this is the list of `type` values and where their pages live (cut `CUT-okf-wiki-and-docs.md` section 2). `type` is the only key OKF requires; its values are free, so this list is ours.

| folder | `type` | authored / generated |
|---|---|---|
| `concepts/` | Concept | authored; the user's own definitions in his words, then a plain restatement; the rules that follow stay in the rule files |
| `rules/` | Rule | authored; points to a section of CLAUDE.md, never copies it |
| `decisions/` | Decision | authored; the decision in our words, no internal question numbers, no private chat words |
| `patterns/` | Pattern | authored; the catalog of `conventions/coding.md` section 2 |
| `playbooks/` | Playbook | authored; how to do one task |
| `references/` | Reference | authored; an ADR, a cut, an external spec |
| `repos/` | Repo | generated |
| `modules/`, `libraries/`, `programs/`, `components/` | Module, Library, Program, Component | generated, plus an authored notes section |
| `workflows/` | Workflow | generated |
| `terms/` | Term | generated (glossary and rename map) |
| `roles/` | Role | authored |
| `cuts/` | Cut | authored; public summary and status |
| `standards/` | Standard | authored; an interface or contract crate (one type, not two) |
| `forms/` | Form | authored |

Frontmatter on top of `type`: `title`, `description`, `status` (draft, stable, deprecated), `sources` on authored pages; `generated {by, at}` on generated pages; `verified` once a check against origin is done. A replaced page becomes `status: deprecated` with `superseded_by`, never deleted. Own keys start with `x-`.
