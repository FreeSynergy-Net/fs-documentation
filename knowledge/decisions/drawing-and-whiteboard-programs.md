---
type: Decision
title: "Drawing and whiteboard are two programs on one module"
description: "fs-draw (drawing editor) and fs-whiteboard (whiteboard) are two description-only programs; they share the module fs-module-drawing, and the whiteboard also uses fs-module-board for free placement."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing
  - resource: https://github.com/FreeSynergy-Net/fs-module-board
  - resource: https://github.com/FreeSynergy-Net/fs-draw
---

# Drawing and whiteboard are two programs on one module

Two programs, one shared module.

- `fs-draw` and `fs-whiteboard` hold only descriptions (forms, texts, sample data, packaging), no code.
- The shared module is `fs-module-drawing`; the whiteboard also uses `fs-module-board` (the Free placement kind).
- The engine of the old drawing editor moves into `fs-module-drawing`.

Written by the bundle owner from the notes of the advisors and the strategy of 14.12.2026; the cut files are internal, so the sources above are the repos concerned.
