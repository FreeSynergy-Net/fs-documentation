---
type: Term
title: "Profile"
description: "One word for a named value set with an optional template: person profile, permit profile, settings profile; one base kind, the sorts extend it."
status: draft
sources:
  - resource: "CLAUDE-2-design.md#3"
x-claude-md-section: "CLAUDE-2-design.md section 3, rule 11"
---

# Profile

A profile is a named value set with an optional template (a parent). The sort is always said with the word:

- **person profile**: a view of someone (what a person shows in one program or group).
- **permit profile**: what a run or a stage may do.
- **settings profile**: a named settings set.

There is one base kind `profile`; the sorts extend it and share one user interface with three states per field: inherited, own, or empty on purpose. Stages and levels (trust levels, test depths, how far something is released) are profiles, one per stage; code reads what the active profile lists and has no level enum with branches per level. A new stage is a new profile and needs no code change. Nothing picks or changes its own profile.

See the rule page [Design rules](../rules/design-rules.md). Written by the bundle owner with the help of an AI assistant (Claude); the detailed cuts are internal working notes.
