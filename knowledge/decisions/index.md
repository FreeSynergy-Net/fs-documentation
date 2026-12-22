# Decisions

Authored pages: what was decided, in our words, with the repos it concerns. Status `draft` until a check against origin.

- [Drawing and whiteboard are two programs on one module](drawing-and-whiteboard-programs.md) - fs-draw (drawing editor) and fs-whiteboard (whiteboard) are two description-only programs; they share the module fs-module-drawing, and the whiteboard also uses fs-module-board for free placement.
- [Tables: module fs-module-table, program fs-data](table-module-and-data-program.md) - The module for person-defined kinds, records and tables is fs-module-table; the program is fs-data. A Table is a kind of CreativeWork; formulas come later through an existing engine behind our own trait.
- [Foreign core crates are used through unpublished adapters](artcraft-adapters.md) - Core crates of the ArtCraft projects (GitHub organisation storytold) are used through unpublished adapter crates inside our own module repos; nothing of theirs appears in our public traits.
- [Base kinds CreativeWork, Document and Page](base-kinds-creative-work.md) - fs-kernel-types has the base kinds and a checked mediaType; no tag yet.
- [Person names: a read-only route for display name and agent mark](person-names-route.md) - The module person serves the route people.names.get / people.names.find: display name and (for get) an agent mark, nothing else.
- [person.facts is seat-only on 0.7.0](person-facts-seat-only.md) - On the 0.7.0 line the command person.facts is answered only to module seats, with a typed answer, and fails closed until the starter attests module seats.
- [AI actors live in the person module as separate sections](ai-actors-in-person-module.md) - A branch (not landed) adds AI actors to the person module: five holder-only commands and a settings record per AI, without secrets.
- [fs-workflows: a read-only program description](workflows-program-description.md) - The program fs-workflows lists workflows and shows the steps of one as cards; it only reads.
- [ArtCraft gap table](artcraft-gap-table.md) - Per area: what we take through adapters and which gaps we build, with existing crates checked first.
- [ai_access: what an AI may see of an object kind](ai-access-on-object.md) - Kind-level word no, view or allowed on the base Object; default no, kinds only stricter, vault is a floor.
- [classification: AS2 tag links to SKOS concepts](classification-on-object.md) - Typed link (scheme name and notation); scheme tables in their own module, CPC first; ISBN and GTIN stay separate identifiers.
- [read_sheet accepted: commands.json is to be retired](read-sheet-retires-commands-json.md) - One sheet parser replaces the committed JSON after object-layer step 1; dimension and old_keys landed.
- [Draco models: convert as a stream, selected by required features](draco-format-convert-content.md) - One additive Format method convert_content (default NotOffered) and FormatSpec.reads_features; the plain glTF output is stored behind a file reference.
