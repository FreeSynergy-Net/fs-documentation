---
type: Decision
title: "One name for repo, crate and object"
description: "The user ruled that the repo, the root crate and the object share one name; the name of the store crate is still open."
status: draft
sources:
  - resource: "user ruling 29.12.2026 (strategy record)"
---

# One name for repo, crate and object

1. User ruling (29.12.2026): the repo, the root crate and the object of a family carry ONE name. For the object family that is `fs-core-objects` (plural, user, 29.12.2026: all plural).
2. Today the repo is `fs-core-object`, the root crate is `fs-object`, the store crate is `fs-objects` and the test kit is `fs-object-kit`. The root crate and the repo take the one name at 0.11 (order of the renames of the tree rule); the others follow in the same wave.
3. Open: the final name of the store crate `fs-objects` (an advisor makes the plan).
4. A rename is one breaking release; consumers move in the same wave, no pointer crate (see [Rename run](rename-run.md)).

Written by the bundle owner with the help of an AI assistant (Claude).
