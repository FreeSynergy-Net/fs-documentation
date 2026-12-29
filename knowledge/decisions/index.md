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
- [Shared object words: clone, link, unlink, archive, unarchive, merge](shared-object-words.md) - six words on Object, each with floors; every new word states its level (All, Family, Kind).
- [Actor graph: Person is the parent](actor-graph.md) - Human, AI and LegalPerson extend Person; no User kind; an account is a reference field.
- [Media content: Document is the base](media-content-document.md) - Image, Audio and Video extend Document; content() replaces blob().
- [Module kit: one module trait](module-kit.md) - every module is a kind of the standard Parts; owner client and settings client move into the kernel.
- [Sheet-only modules are started by the shared host](sheet-only-module-start.md) - a signed catalog entry grants the module name; reserved and duplicate names are refused.
- [Public reach and the landing route](public-reach-and-landing-route.md) - public reach needs a runner proof for the exact commit; CR-2 full run.
- [Rename run: a rename is a breaking release](rename-run.md) - consumers move in the same wave; no pointer crates (`CLAUDE-2-design.md` section 4, rule 13).
- [fs-lib-jscalendar becomes fs-format-jscalendar](jscalendar-one-package.md) - one package under the format name, part of the rename run (batch B8).
- [vault: typed secrets for a module, and the prompt the service runs](vault-typed-secret-and-prompt.md) - A typed secret waits in the vault only, bound to door and command, claimed once; the vault service runs its own pinentry process and ends it at the deadline.
- [Kernel diet and the three waves](kernel-diet-and-waves.md) - the kernel is mechanism only; kernel, format and display waves first; the type roots move in their own breaking release after them.
- [Standard state words: enabled, disabled, locked, hidden, sensitive, secret, read-only](object-state-words.md) - Seven fixed state words; "lock" never "protect"; a lock is set and lifted by a human only; sensitive and secret are two levels.
- [Profile and variant: two different things](profile-and-variant.md) - A profile is the same object with other values and goes with the original; a variant is a different object of its own and stays; the person structure from kind to program.
- [Crate registry: the sparse index in the Repository](crate-registry-sparse-index.md) - the registry freesynergy lives in crates/ of the Repository repo; the old fs-crates index is frozen.
- [Trunk and branch names](trunk-family-names.md) - fs-core-os, fs-core-connections, fs-core-operator; fs-core-object repo; what is still open.
- [module_unit: one transaction for a module's writes](module-unit-one-transaction.md) - all-or-nothing writes with read-guards; module_list_owned.
- [Guard: human-only, device-proven words](guard-human-only-words.md) - eleven words change the AI guard; state on branches.
- [NoticeKind: what is not built yet](not-built-notice-kind.md) - one closed notice kind with a feature key; a log row per use.
- [One name for repo, crate and object](one-name-repo-crate-object.md) - the user's rule; the store crate name is open.
- [No migration musts stays](no-migration-musts-stays.md) - also after V1, until the user says otherwise.
- [fs-os-linux is cut](fs-os-linux-cut.md) - what stays (package kinds, repo sources, process query, privilege, tool list) and what goes.
- [CI gap: fs_os_fake rows never run](os-fake-ci-gap.md) - the cfg is not set by the shared check workflow.
- [Format characters: one list](format-characters-one-list.md) - fs-core-characters holds the one Cf list; person text refuses only bidirectional controls, a standard name every Cf.
- [What protects a release](release-protection.md) - two tag rows, CI, signing, the additions-only index check, a post-release row; the click gate is gone.
