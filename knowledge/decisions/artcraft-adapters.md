---
type: Decision
title: "Foreign core crates are used through unpublished adapters"
description: "Core crates of the ArtCraft projects (GitHub organisation storytold) are used through unpublished adapter crates inside our own module repos; nothing of theirs appears in our public traits."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-table
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing
---

# Foreign core crates are used through unpublished adapters

- The adapters are workspace members with `publish = false` inside the module repo that ships the service (`fs-module-drawing` has them today; `fs-module-table` and `fs-module-document` follow when their adapters are built), built only into that module's service.
- The library and contract crates of the module stay free of foreign types and stay publishable.
- Reason: the foreign crates are git dependencies, not on crates.io, and a published crate cannot depend on a git source.
- Foreign code is never changed or forked (see the rule on foreign code); we pin an exact revision and follow upstream.
- Licence: the repositories read declare `MIT OR Apache-2.0`; their notice files ship with our packages.
- No contact with the authors so far.

Written by the bundle owner from the notes of the advisors and the strategy of 14.12.2026; the cut files are internal, so the sources above are the repos concerned.
