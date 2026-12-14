# Decisions

Authored pages: what was decided, in our words, with the repos it concerns. Status `draft` until a check against origin.

- [Drawing and whiteboard are two programs on one module](drawing-and-whiteboard-programs.md) - fs-draw (drawing editor) and fs-whiteboard (whiteboard) are two description-only programs; they share the module fs-module-drawing, and the whiteboard also uses fs-module-board for free placement.
- [Tables: module fs-module-table, program fs-data](table-module-and-data-program.md) - The module for person-defined kinds, records and tables is fs-module-table; the program is fs-data. A Table is a kind of CreativeWork; formulas come later through an existing engine behind our own trait.
- [Foreign core crates are used through unpublished adapters](artcraft-adapters.md) - Core crates of the ArtCraft projects (GitHub organisation storytold) are used through unpublished adapter crates inside our own module repos; nothing of theirs appears in our public traits.
- [Base kinds CreativeWork, Document and Page](base-kinds-creative-work.md) - fs-kernel-types has the base kinds and a checked mediaType; no tag yet.
