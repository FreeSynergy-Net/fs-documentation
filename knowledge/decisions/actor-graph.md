---
type: Decision
title: "Actor graph: Person is the parent; Human, AI, LegalPerson extend it; no User kind"
description: "Person is the one actor anchor; Human, AI and LegalPerson extend it; an account is a reference field, not a kind; what an account may do is a permit profile."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
---

# Actor graph: Person is the parent; Human, AI, LegalPerson extend it; no User kind

- `Person` is the actor anchor: one real person or actor. It moves into the data model as a sheet.
- `Human`, `AI` and `LegalPerson` extend `Person`. `LegalPerson` also extends `Group`, so it reaches the directory through its Group side.
- There is no `User` kind. An account is not a kind of human. What an account may do is a permit profile.
- `Human` has a field `account`: an optional reference to the directory account. Kanidm stays the truth for login, credentials and groups. The field is filled by the SCIM/OAuth sync, never typed, and stays empty until the real account exists.
- `AI` has no `account` field. Its floors are named rules on its sheet (never admin, never sign, never change its own settings, never invite bots). The door enforces them.
- A written-down contact is a profile. It attaches to a `Person` through the `describes` reference and never merges with a real person.
- Today's actor kinds become sheets in this graph. The actor-kinds crate becomes an actor view (an adapter), not a second graph.

Sources: `ideas/CUT-object-layer.md` section 2 (internal cut, not linked). The profile attach rule is in section 15 of the same cut.

Written by the bundle owner with the help of an AI assistant (Claude).
