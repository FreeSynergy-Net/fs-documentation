---
type: Decision
title: "Rename run: one release per renamed crate, no forced consumer pin round"
description: "A crate rename costs one release of the owning repo; the old published name becomes a generated pointer, and consumers switch when they are next touched."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/data/rename-stage2-map.toml
---

# Rename run: one release per renamed crate, no forced consumer pin round

- A rename costs ONE release of the owning repo. No consumer has to release again to follow it.
- The old published name gets a generated pointer (`pub use`) in the same release that introduces the new name. Consumers keep building on the old name and switch when they are next touched.
- A gate lists the users of old names. A new use of an old name is red; the list may only get shorter.
- Crates consumed by git tag see the new name when they bump the tag; the bump commit changes the name in the same go.
- State of 23.12.2026, measured on origin main: 17 pairs done (types and interfaces), 81 pairs open in 20 repos, 67 crates not yet in the map.
- Work runs in batches by owner lane (batch B1 to B8 in the cut).

Sources: `ideas/CUT-rename-run-plan.md` and `ideas/CUT-rename-stage2-run.md` (internal cuts, not linked).

Written by the bundle owner with the help of an AI assistant (Claude).
