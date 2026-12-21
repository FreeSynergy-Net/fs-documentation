# Rules

Pointers to sections of `CLAUDE.md`. The rules stay there; nothing is copied.

- [Language: English, always](language.md) (section 0) - Every message, file name and handoff is English; quoted German names are fine, writing German is not.
- [Workflows first](workflows-first.md) (section 1) - Find the workflow that covers a job and work exactly by it; no matching workflow means create or extend one first.
- [When something fails, fix the workflow](fix-the-workflow.md) (section 2) - A failure is closed by improving the workflow (a step or a check) and running it again, not by working around it.
- [Sessions: restart, clear, context](sessions-and-context.md) (section 3) - Read the context value, never estimate; below 25 % no clear; from about 60 % start nothing new; never compact.
- [Tests and releases](tests-and-releases.md) (section 4) - Only `cargo check` during work, one test run per finished module, releases only by CI from a tag, Windows always on.
- [Timebox and visibility](timebox-and-visibility.md) (section 4a) - Every order has at most 60 minutes and a budget; visible progress or a named blocker every 60 minutes; no idle waiting.
- [Develop against local states](local-states.md) (section 4b) - During work dependencies point to local heads of neighbour repos; tagging happens only at the bundled release.
- [Entry](entry.md) (section 5) - Everyone looks at the checklist; strategy and controllers start from their own files.
- [Everyone maintains the checklist](checklist.md) (section 6) - Every repo has its own `CHECKLIST.md`; a finished line is ticked in the commit that does the work; new ideas become new repos.
- [Rust first](rust-first.md) (section 7) - Programs, modules and libraries are Rust; a recurring job is a workflow over module commands; small tools only as short callers.
- [Design rules](design-rules.md) (section 7a) - Pattern first, objects instead of match chains, logic in the object, no bare primitives, define once, no icons in code, nothing hard-coded, stages are profiles.
- [Three roles: data, operator, workflow](three-roles.md) (`conventions/coding.md` section 2b) - Data, an operator answering yes / no / open, and a workflow that follows the answer; open is never yes.
- [The user's principles](principles.md) (section 8) - Use what exists, standards first, one standard one module one source of truth, inside always ActivityStreams 2, never lie.
- [Technical terms stay English](technical-terms.md) (section 9) - Terms such as worker, reviewer, branch, release, module are never translated; a new term is explained once.
- [Foreign code: never rebuild, always follow upstream](foreign-code.md) (section 10) - Foreign code is never changed or forked; changes stay in wrappers, adapters and settings in our own crates.
- [Before anything new: leftovers first](leftovers-first.md) (section 11) - Check uncommitted and unfinished work before starting; finish it or classify it, never leave it silently.
- [Programs have zero own code](programs-zero-code.md) (section 12) - A program repo holds only descriptions, manifest, texts and packaging; code lives in modules, libraries, kernel and components.
- [Who does what: four levels](who-does-what.md) (section 13) - Every task goes to the lowest level that can do it safely; every agent call names its model.
- [Windows installers: one MSI per kind, machine-wide by default](windows-msi-per-kind.md) (ADR 0051 addendum) - Each package kind has its own MSI; install is machine-wide with one admin prompt, per-user only as the person's own choice with a weaker-line and digest check.
- [A rename moves the thing and fixes every reference](renames.md) - no compatibility symlinks or leftover old names (section 0).
- [Names are full words, short forms are synonyms](synonyms.md) (user rule 21.12.2026) - The full word is the real name; short forms are synonyms kept as data; only names are case-insensitive, values never. Planned, in review.
- [Blinc boundary (known gap)](blinc-boundary.md) (section 10) - Until Blinc is on crates.io the starter, forms and components link each other by git tag; accepted for starter 0.7.0 and forms 0.9.0, ends when Blinc is published.
- [Typed parameters](typed-parameters.md) (user decision 21.12.2026) - `target = <kind>` accepts every kind that extends it, by one is-a check at the edge; not yet in place.
- [Everything is an object](everything-is-an-object.md) (user decision 21.12.2026) - Special needs are an extension, never an if/else branch; objects are reused everywhere.
- [Object, value, variant or profile?](object-value-variant-profile.md) (user decision 21.12.2026) - Decide with 2 to 3 users as proof; name the kind; write the why.
- [Classification](classification.md) (user decision 21.12.2026) - Standard codes on everything; CPC classes are objects; ISBN and GTIN are separate item codes.
