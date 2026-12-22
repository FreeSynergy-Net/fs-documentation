# Coding rules (all FreeSynergy repos) — ADR 0043

Read before writing or changing any code. Applies to Opus, Sonnet and humans alike.

## 1. Program against interfaces
- Every capability is first a **trait** (or a Cap'n Proto interface between programs, ADR 0021).
  Callers depend on the trait, never on a concrete type. Concrete types live behind it.
- Standards first: the interface follows the data standard (ADR 0014), not the other way round.
- Public API = traits + small data types. Implementations are `pub(crate)` unless there is a reason.

## 2. Design patterns — always, and named
Rust has no classes, but the patterns map cleanly. Use the pattern, and **say which one** in the
module doc (`//! Pattern: Repository over Store (strategy for the backend)`).

| Pattern | Rust form | Typical use here |
|---------|-----------|------------------|
| Strategy | trait + `dyn Trait` / generic `T: Trait`, one object per variant (design rule 2); a `match` only over a small CLOSED set, in exactly ONE place | storage backends, tile sources, highlighters, key providers |
| Repository | trait with CRUD/query over a `Store` | contacts, calendar, wiki pages |
| Adapter | struct wrapping a foreign type, implementing our trait | vCard/ICS/Markdown import, Blinc behind our components, Turso behind `Store` |
| Facade | one small type that hides a subsystem | `fs-hub-client`, program cores' entry points |
| Builder | `XBuilder` with `build() -> Result<X>` | complex construction (queries, compiler commands, envelopes) |
| Command | one object per operation behind a trait with `apply`/`invert` (an enum only for a small closed set, one `match`) | undo/redo, activity log |
| Observer | `tokio::sync::broadcast`/`watch`, listener traits, or closures the caller hands in | subscriptions, change streams |
| State | one object per state behind a trait, or typestate generics (an enum only for a small closed set) | invitations, drafts, connections, delivery state |
| Template method | trait with provided default methods | shared flows (import → validate → store) |
| Extension by delegation | a trait with default methods plus delegation to the parent object; the child programs only what differs (`extends` is declared, several parents allowed, never copied code); only where "is a kind of" is true | legal person extends person and group |
| Decorator | wrapper implementing the same trait | `CachedSource` over `TileSource`, logging, metrics |
| Newtype | `struct ObjectId(Uuid)` | ids, units, validated values |
| Iterator | `impl Iterator` | paging, expansion (recurrences), tokenising |
| RAII / Guard | `Drop` | transactions, subscriptions, locks |
| Registry | key → trait object; a new kind registers itself and nothing is matched | mark kinds, representation register (ADR 0023) |
| Factory | fn/trait creating trait objects from data or config, never from a `match` over the kinds | choose backend/source at runtime |
| Extension Interface | a root trait plus one extension trait per toolkit or capability (`trait Ext: Root`); the part that needs a foreign type lives in the extension, the root stays neutral | `Mounted` (neutral) and `BlincMounted` (Blinc `Div`) of the components |
| Value object | small immutable type, compared by value, valid on construction | dates, addresses, rules, plans |
| Specification | pure predicate over a value, combinable | the "encrypted only" gate, validation rules |
| Null object | a type that implements the trait and does nothing, on purpose | no-op listener, empty source |
| Composite | a tree of the same trait | nested layouts, nested filters |
| Memento | an opaque snapshot to restore or read from | undo, consistent reads |
| Visitor | one function per variant, kept outside the data; a small closed enum may use one `match` outside the data, a growing set becomes objects | walking a document or schema |
| Interpreter | evaluate a small language over its tree | recurrence rules, queries |
| Unit of Work | remembers what was there at the start and writes only what changed | form drafts |
| View function | a pure function from state to elements (Model–View–Update) | the views of components and workbenches |
| Data structure | name it: `Data structure: Fenwick tree` | heights of messages, a keyed forest |
| Capability object | a type only one place can hand out; holding it is the right | the port of a guard, a local enrolment |
| Remote Proxy | struct that implements the same trait as the remote object and forwards calls over a transport (socket/RPC) | ports over fs-rpc, e.g. ProposalSource, PersonSource, directories |
| Pipes and Filters | chain of stages with the same interface (iterator adapters, stream, middleware); each stage knows only its input and output | import pipeline, processing chains, effects on media |

**Tell, don't ask; extend, don't copy (design rule 3).** Outside code TELLS an object what is wanted and gets yes, no or what is missing; it never fetches the object's data and decides for it. A thing's rules stand only in its object. If two objects do the same, one extends the other and only the difference is programmed (a trait with default methods plus delegation to the parent; never copied code; only where "is a kind of" is true). Rights and security checks stay in the door, enforced once.

**Profiles, not level enums (design rule 11).** Stages, levels, trust, test depth and what a run may do are named profiles (data with an optional parent). Code reads what the active profile lists; it never has a level enum with per-level branches. A new stage is a new profile. Nothing picks or changes its own profile.

**No primitives, nothing hard-coded (design rules 7 and 10).** A public type, trait or command never takes or returns a bare `String`, number or `bool` the caller must interpret: the value is parsed ONCE at the outer edge (wire, file, DB column, user input) into a meaningful object with its check inside. Limits, texts, paths, policies, lists and defaults are named data with a changeable default; only the shape, facts of a standard and security floors (stricter yes, weaker never) stay in code. An open set of BEHAVIOUR is never an enum with `Other(String)`; only data values may carry such a case (see the vendor values in §8).

**Closed set or objects (design rule 2, 02.12.2026).** Several variants or decisions = several objects behind ONE trait; a new kind is a new object and existing files stay untouched. `if` is not banned. A `match` over a small CLOSED set is allowed in exactly ONE place; if the distinction spreads to several places or the set can grow (routes, formats, legal forms, procedures, price kinds, platforms), it becomes objects. Whoever touches such code moves the logic into the object when that is small, else leaves a card (design rule 12).

**Replace, never wrap (design rule 13, 23.12.2026).** A shape that is decided to be replaced is replaced in ONE breaking release of the owning crate, and its consumers move in the same wave. No adapter, no pointer crate, no re-export of an old path, no deprecated wrapper of the old shape. A `#[deprecated]` mark only warns outside users, names its removal release and sits in the same commit as the CHANGELOG line "Removed in X.Y". No new code is written against a shape that is decided to be replaced. (The Adapter row above is for foreign types behind our trait, never for keeping our own old shape alive.)

No pattern for its own sake: pick the one that makes the code reusable and testable, and write why.

**Name only what is really there (2026-11-07).** A module head names a pattern from this table, plus how it is used here. A name that is not
in the table is reported to the strategy session, not invented. A file of constants is not a Registry, because nothing is looked up by
kind: it says `Constants`. A test file names what it tests; it has no pattern of its own. A type split over several files says so: `Adapter, part of MatrixProvider`. The check before a tag compares the name with the code.

**A small file without behaviour may say so (project owner, 2026-11-07):** `Pattern: none`, for error lists, plain data, constants, a single pure function or a small set of them for one concept, and a thin binary. A
made-up name is worse than an honest "none". Anything with behaviour still names a pattern and sits behind an interface. "Behaviour" here means state or side effects: a function that only computes its result from its arguments has none. A fixed sequence that reads, writes or calls out names its pattern (usually Facade or Template method), except the thin binary. If nothing fits, report it.

## 2a. Text a person reads (ADR 0057)
Translation itself comes later (ADR 0053), but text must be translatable from now on.
- No sentence a person reads inline in code, and no `words.rs` or `labels.rs` file of constants. Every string a person can read is a TEXT OBJECT (design rules 8 and 12): named, all languages inside the object, defined once, referred to by its name. Whoever touches a file with a bare user-visible string converts it in the same go; a new text is a text object from the first line.
- A whole sentence with named placeholders, never joined from pieces: word order differs between languages. New text does not use positional `{}`.
- Code never decides by comparing text. It decides by a type, an id or a problem type.
- Numbers, dates and plurals are not formatted by hand when a reader sees them, as far as the code can avoid it.
- Log lines and developer errors stay English and are not translated.

## 2b. Three roles: data, operator, workflow

Every idea is built from the same three roles, so a later idea needs no refactoring.

DATA is the object (task, event, place, class record); its rules and defaults are data, and a default comes from an optional parent (template, prototype, group, a classification such as a CPC class) by inherit / own / empty, never from code.

An OPERATOR decides one question about data and answers yes / no / open with a reason (decision standard `fs-kernel-decision`, released `Condition`); it changes nothing, runs nothing, and its yes is never a permission (rights stay in the door).

A WORKFLOW is the action that follows an answer: descriptive steps over module commands, one per kind of action for all objects (design rule 15); it never decides inline, a step asks an operator and branches (weather on a task: yes continue, no `reschedule`, open keep the date; works without CPC because the condition sits on the task). Open is never yes: the caller does not act on open.

## 3. Small files, many of them
- **One concept per file.** Guideline: **≤ 200 lines**, hard limit **300** (tests included —
  split tests by feature into `tests/<feature>.rs`). Generated code is exempt.
- Folders mirror concepts: `src/store/mod.rs` (trait) + `src/store/turso/{schema,query,undo,…}.rs`.
- `mod.rs`/`lib.rs` only declare modules and re-export; no logic there.

## 4. Reuse before writing
- Look first: existing FreeSynergy crate? existing permissive crate (ADR 0015)? Only then write.
- Shared code moves into a shared crate instead of being copied between repos.
- **Versions (ADR 0045, addendum 2026-11-23):** read versions and ranges only with the crate `semver`, package versions only with `rpm-version` (RPM EVR), name + version only with `fs_types::interface::{InterfaceVersion, InterfaceReq}`; no repo writes its own version reader (gate V-9 in fs-release).

## 4a. Translating foreign code into Rust (license rule)

Translating code does not change its license. A Rust port of GPL code is still GPL code (a derivative work), also when an AI translates it.

- **Before every "we port X":** record the license of the source (SPDX id and where it was read).
- **Permissive source** (MIT, BSD, Apache-2.0, Zlib, ISC, 0BSD …): it may be read, used as a template and ported. Keep the copyright notice and the license text; publish the result as its own crate under `MIT OR Apache-2.0` where the source allows it; state AI help openly.
- **GPL, AGPL, LGPL, unknown or no license:** never use it as a template, never let an agent read its code for a port. Instead: find a permissive implementation, or write from the published specification. Until then a tool under such a license may only run as a separate program (own process, own package), never linked.
- **Specifications and standards** are the normal source for a new implementation; cite the section you implement.
- Reviewers check the recorded license for every port. No record, no merge.

## 5. Refactoring is part of the work
- Every change leaves the code at least as clean as before. When a file passes the limit or a
  second implementation of an idea appears → refactor now, not later.
- Refactoring commits are separate from feature commits (`refactor: …`), tests stay green.

## 6. Documentation — for people and for the next agent
- `//!` module doc on every module: purpose, **pattern used**, how it fits.
- `///` on every public item (`#![deny(missing_docs)]` in libraries).
- `DESIGN.md` per repo: architecture, **pattern map** (which pattern where, why), decisions, a
  **State** section kept current at every commit.
- Examples in `examples/` for every public entry point.

## 7. Quality gates (before every commit)
`cargo fmt --check` (without `--all`: `--all` also checks path dependencies of other repos) · `cargo clippy --all-targets -- -D warnings` (with `clippy::pedantic` as warn) ·
`cargo test` · the Rust rules gate of fs-tool-release (action `rust-rules`: file length, module docs, pattern line) ·
Rust hygiene (ADR 0041).

## 8. Dependencies between our repos
- Our own crates come from the registry `freesynergy` with a caret requirement (`fs-kernel-types = { version = "0.2", registry = "freesynergy" }`); never `git`, `rev` or a committed `path` on a neighbour repo. Raise the lower bound only when the code needs the new item.
- Versions: one line, `main`; adding is a patch, changing or deleting a public item is a minor in 0.y; every publishable crate has its own version, its own `CHANGELOG.md` and its own tag. Details and the registry rules: `ideas/CUT-release-lines.md` §13 and §17 and design rule 13.
- A repo that publishes a library tracks its `Cargo.lock` (the release workflow packages with `--locked` and refuses a repo without a lock).
- Developing against unpublished neighbours: a patch file OUTSIDE the repo, used as `cargo --config <file> check -p <crate>`; never commit `[patch]`, `[replace]` or `path =` on neighbour repos. A fresh clone must build; check it in the scratch area of the build machine, never in `/tmp`.
- Growing public `enum`s and structs of a contract are `#[non_exhaustive]`; a `match` on one outside its crate has a catch-all arm that reports visibly, never swallows an unknown value.
- Vendor values (names, address kinds) travel as text with a round-trip test; a hand-written `#[non_exhaustive]` enum with `Other(String)` is allowed ONLY for such DATA values, never for an open set of behaviour (that is objects, §2).

## 9. Trait folders (locked interfaces) — binding (b7, 2026-11-16)
- The folder `<trait>_v<n>/` lives in the crate that carries the trait as its public API: the interface (contract) crate, or the lib or module crate that owns the trait. Never in a program repo (programs have zero code).
- `draft/` in the `testdata` crate holds the trait **only while it is a draft**; when the trait is locked, it moves to its fixed place (above).
- The Cap'n Proto contract always lives in `fs-kernel-interfaces/schema`, never next to the trait folder (plus its line in `fs-kernel-interfaces/data/capabilities.txt`).
