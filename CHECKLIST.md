# Checklist: fs-documentation

These are the open items for this repo.

- [ ] 29.12. `docs/en/start/stability-promise.md` is a draft. Open: (a) the owner's confirmation of section 5 (no migration required before V1, a migration with every major after V1); (b) every repository's CHANGELOG head links to the page (the tool's release check can demand the link); (c) after V1 the draft mark comes off.
- [ ] 31.12.2026 FINDING for the question "delete docs/de?" (looked, deleted nothing): `docs/de` is NOT on main (removed in d93ee80c on 14.12.2026, PR #2; English only). Mentions that remain on main: `.gitignore` line 35, `scripts/gen_decisions.py` lines 21 and 25, `scripts/test_folder_indexes.sh` line 33, the ADR texts that tell the history (0002, 0007, 0008, 0011) and `conventions/CONVENTIONS.md` line 183: the items below cover the scripts; the history texts stay. Nothing in the repo is left to delete.
- [ ] ADR 0011: add the same one-line English status as ADR 0002 ("docs/de removed on 14.12.2026 (PR #2); English is the only documentation language").
- [ ] `scripts/gen_decisions.py` (lines 21 and 25) still writes `docs/de/decisions`, `scripts/test_folder_indexes.sh` (line 33) copies it, and `.gitignore` (line 35) lists it: drop the German output so `docs/de` is never recreated, then re-prove that `mkdocs build --strict` after `gen_decisions.py` leaves no `site/de`.
- [ ] German-only tools (`scripts/doc_sync.py`, the move rules, `scripts/_archive`): list them in the Python inventory and remove or replace them.
- [ ] Old `/de/` links now answer 404: accepted for now; add a catch-all redirect only if a decision asks for it.
- [ ] Knowledge bundle `knowledge/`: seed exists (index, types, log, capture repo pages); next the other generated kinds and the authored folders.
- [ ] CI gate for the bundle: OKF conformance, `type` present, links resolve, sources on every Rule and Decision page, English names, public-text check.
- [ ] Generator `okf-generate` in fs-tool-release (Rust) for repo, module, library, program, workflow and term pages, reading remote heads only; until then `knowledge/` pages come from the interim script in the seed, a small tool (CLAUDE.md section 7 exception).
- [ ] Rules and roles pages are drafts: check each Rule page against CLAUDE.md (every one, per the cut) before `verified`; term pages (glossary, rename map) wait for the generator.
- [ ] `sources.resource` of Rule and Role pages is `CLAUDE.md#<section>`, not a URI: decide with the advisors where CLAUDE.md is published (the bundle is public) and fix the form.
- [ ] Capture slice: decision pages and the doc page "Take a screenshot" (English; German as text data).
- [ ] Settings slice: repos fs-settings and fs-module-settings, standard `settings`, doc page "Settings: what you can change and how".
- [ ] Stock of the old documentation: keep, rewrite or delete per page (outdated is deleted).
- [ ] Later: an OKF import/export format module for the wiki and writers programs.
- [ ] Findings from the bundle pages, for the owning repos (a card in each repo's own checklist): `fs-files` and `fs-draw` hold Rust crates (replaced by the new description-only programs); `fs-data` has a `CLAUDE.md` at its root; `fs-files` says version 0.0.11 in Cargo.toml, 0.0.10 in the README and tag v0.0.9; checklists of `fs-module-workflow` and `fs-kernel-starter` contain internal words (question numbers) in a public file.
- [ ] Bundle: workflow flows package page and the demo path wait for the push of the `fs-workflow-flows` repo (empty on origin).

Prepared with the help of an AI assistant (Claude).
- [ ] 21.12. "Stays free" paragraph in the manifest, plus a check for any contributor agreement · a short plain paragraph in the manifest that everything we publish stays under a free license and contributors assign no rights that allow later closing; honest that permissive licenses allow closed derivatives while the original stays free; check whether any contributor agreement (CLA) or assignment exists in our repos; English only
- [ ] 21.12. Add Parameter Object pattern to coding conventions · Add "Parameter Object" to fs-documentation conventions/coding.md section 2
- [ ] 21.12. ADR "Program without build" and ADR "Module resolution and signature" (sigstore from CI)
- [ ] 21.12. ADR 0011 English status line · Add the same one-line English status that ADR 0002 has (German docs removed on 14.12)
- [ ] 21.12. ADR 0071 addendum · "every module" instead of "every program"; logical export instead of a DB file; target Storage Box via SFTP port 23 with sub-account per owner; data kinds connection, location, activity, draft and trash not backed up by default
- [ ] 21.12. ADR 0077 addendum for the name fs-lib-appstream instead of fs-metainfo
- [ ] 21.12. ADR 0093 line 194 says "Item 5" and must say "Item 4"; templates for the Rust gitignore and cargo config must follow the registry rule · Small documentation fixes.
- [ ] 21.12. ADR 0096 addendum: frontend descriptions live in the program package · Needed for the move of frontend descriptions out of fs-forms into the program packages
- [ ] 21.12. ADR 0096 amendment point 18 · The record drops the old records board type (RecordsBoard) at point 18; the write step is a helper task.
- [ ] 21.12. ADR 0099 addendum still says [frontend] · the wording must say [[frontend]] in German and English, and the people forms README too
- [ ] 21.12. ADR 0105 addendum: browser is one more runner, but not a launcher (loaded by address) · One sentence
- [ ] 21.12. ADR 0107 and 0105 now outdated in places · ADR 0107 points E8 and E9 and ADR 0105 context point 6 are outdated after the workflow cut; they need an addendum
- [ ] 21.12. ADR amendments 0076 and 0087 for the whiteboard and presentation split and the names decided 01.12. · Amendment after the decision.
- [ ] 21.12. ADR boundary: every process under the human user's id counts as the human; the MCP "as" option must never take the actor from the command line once MCP is built
- [ ] 21.12. ADR consistency review items from the documentation bundle review · Decide or fix: S1 second replacement of decision 8 by E8 (accept or revert); S4 UCUM reference card 32 and ADR 0103; S5 ADR 0094 point 2 "behind fs:exec" does not fit the WASM probe; S6 ADR 0049 accepted and 0101 draft for the same rule; S7 ADR 0070 accepted without evidence; S8 pattern lines of 0076 and 0095 differ from catalog and groups plan
- [ ] 21.12. ADR drafts A to F worked in (V-2) · Work the ADR drafts A to F in (from 0109)
- [ ] 21.12. ADR follow-ups for ten decision records · Amend ten architecture decision records (0097, 0086, 0096, 0098, 0099, 0100, 0061, 0024, 0101 and the default data directory) plus the facet-is-frontend note E8.
- [ ] 21.12. ADR for the standard for components (draft in ENTSCHEID-zeichnen section 7) to add to the documentation
- [ ] 21.12. Age as the module's standard, KDBX for import and export · before the pin: verify the age crate's maintenance, dependency tree and builds for Windows, wasm and iOS; fallback is OpenPGP through the existing rPGP library
- [ ] 21.12. Artcraft gap decision page: Loro plus iroh · correct the collaborative editing decision to the CRDT Loro and the transport iroh, and mark the earlier candidate as rejected
- [ ] 21.12. Blinc upstream and documentation of Blinc expiry · documentation of the temporary Blinc approval and its expiry in the OKF bundle
- [ ] 21.12. Block document model (block, mark, style) · Documents as blocks with marks and styles named after the ODF model, structure by a document library, own style adapter, no fork
- [ ] 21.12. Block object addendum draft · The addendum draft (block as own AS2 object, profile fsd:) is not finished
- [ ] 21.12. Build the fs-okf tool with check and generate subcommands · Rust tool in fs-tool-release for the knowledge bundle: check (standard conformance, types, sources, links, public text, generated hash) and generate (repository pages from origin); packages P-1 to P-4
- [ ] 21.12. Byte-identical round trip test changes (ADR addendum) · The round-trip test of the editor decision becomes "stable after the first save"; an ADR addendum is later
- [ ] 21.12. Calendar view pages to strike · The documentation calendar-view pages must be struck
- [ ] 21.12. Capture slice of the knowledge bundle · Decision pages and the documentation page "Take a screenshot" (English text, German as text data)
- [ ] 21.12. Check rule pages against the governing document · Every rule page in the knowledge bundle is checked against the governing document before it is marked verified; term pages wait for the generator
- [ ] 21.12. Checklist note for the rank change · After landing, the checklist needs a line that the rank copies in board and planning are replaced by the registry library; no own line exists yet
- [ ] 21.12. Checklist of fs-module-map and others not visible · The wiki pages name open lines that are only in the repo file (e.g. fs-module-map and fs-module-picture review notes N1 to N4); not copied, see the repo checklist
- [ ] 21.12. CI gate for the bundle · OKF conformance, type present, links resolve, sources on every rule and decision, English names, public-text check
- [ ] 21.12. Closed formats need a legal check · a check card for closed file formats before we rely on them (decision needed)
- [ ] 21.12. Coding rules: MPL and EPL licences in no group, and lint table check missing (non_exhaustive) · S3: coding.md section 4a puts MPL and EPL in no group; S9 and the addendum at line 2119: the lint table check for non_exhaustive is missing in coding.md section 8 (line 117)
- [ ] 21.12. Complete the rename map page (55 of 95 rows missing) · The page shows the first 40 of 95 crate rename rows; the other 55 are read in the source file only
- [ ] 21.12. Correct GESAMTBILD line 66 · viewer in Blinc, not in a Bevy runner
- [ ] 21.12. Correct the "shop equals group" wording in the module connections overview · The correction is in the resources plan; the overview file still needs it
- [ ] 21.12. Correct the Argon2id sentence in the vault ADR to scrypt · the ADR names Argon2id for the passphrase, but the age format uses scrypt
- [ ] 21.12. Correct the planning documents, skills and wiki to the new decisions · The project rules, the skills and the wiki must match the decisions of 20 Dec
- [ ] 21.12. Create the remaining bundle folders · Only rules, roles, playbooks, decisions, terms and repos exist; patterns, references, modules, libraries, programs, components, workflows, cuts, standards and forms get folders with their first page
- [ ] 21.12. Decide: one tool with two subcommands, or two · Lean: one (decision needed)
- [ ] 21.12. Decision record 0076 (organization, event book) must be aligned · the decision record conflicts at four places: event book, offer and commitment must move to resources, place to places, vote to decisions
- [ ] 21.12. Decision records 0063 and 0105 and 0049 and 0104 contradict each other · the follow-up notes must resolve these two conflicts before the rest of the addenda
- [ ] 21.12. Delete superseded documentation · Delete temp, todo, scripts archive, pages on facets, given-up names and superseded ADRs 0007, 0008, 0080 in one reviewed commit
- [ ] 21.12. Deploy workflow of documentation: pin actions to full SHA like check.yml · Review ADR-N2 suggestion S5
- [ ] 21.12. Do not cite unlanded ADRs · Records 0106 to 0108 exist only on branches or locally (the folder ends at 0105); drafts must not cite them as landed.
- [ ] 21.12. Docs fs-writers page after its tag · OKF page for the writer program waits for its tag
- [ ] 21.12. Documentation check still runs a Python script (mkdocs) · Rule is Rust first; replace or justify
- [ ] 21.12. Documentation of template and fill files · The documentation must describe the template and fill files (level 1 work)
- [ ] 21.12. Documentation pages for table kinds · wiki pages for the row table and grid table kinds
- [ ] 21.12. Documentation scripts doc_sync.py, gen_component_indexes.py, gen_frontend_indexes.py, check_components.py to Rust
- [ ] 21.12. Documents and wiki split · "fs-texts" splits into a documents program and a wiki program, both new data-only programs; three user questions open (names, when the replaced flag takes effect, look without formatting)
- [ ] 21.12. Draft ADR 0074 for style layers · The draft exists as a local commit (bb493321) and must be finished (started)
- [ ] 21.12. Duplicate check_rust_rules.py in fs-documentation (fs-release has the real one) · remove the duplicate
- [ ] 21.12. Facts about channels corrected · RFC 3261 is a Proposed Standard; rsip license is MIT (crates.io field is wrong); WHEP is draft 05; LiveKit's Rust SDK wraps libwebrtc, a C++ library
- [ ] 21.12. Frontmatter parser: maintained yaml parser (serde_yaml is archived); duplicate-key behaviour to test first
- [ ] 21.12. Gaps from the ArtCraft inventory added to the overall picture · add a section for presentation (slides), page layout, PDF documents, manufacturing and the CAD core to the overall picture, with a short table of wrapper ratings per program
- [ ] 21.12. Gate log of the documentation review lacks the return-code line and head SHA · S10: the gate log has no return code line and no head commit hash
- [ ] 21.12. Generate program documentation from the blueprint (interface, admin, change list)
- [ ] 21.12. German human docs as generated text data · German of human docs generated into a German folder from text data beside the page; later text objects
- [ ] 21.12. Hand edits of generated pages: refuse by content hash or by header comment · Lean: content hash in the frontmatter (decision needed)
- [ ] 21.12. Import and export module for the wiki format · Later: a module for importing and exporting the knowledge format, for the wiki and the writers program
- [ ] 21.12. Install documentation · name the fingerprint for comparison and state honestly that the release rpm is secured only over HTTPS (dnf asks twice, which is not an error)
- [ ] 21.12. Knowledge bundle: remaining generated kinds · The seed of the knowledge bundle exists; next come the other generated page kinds and the authored folders (started)
- [ ] 21.12. Local links: resolve ourselves; external link checking only where needed
- [ ] 21.12. Manifest sentence "We measure how the server is doing – never what people do." goes into the manifest at the next doc run · Decided 01.12. (question 94); the name is HEALTH, not telemetry.
- [ ] 21.12. manifesto tone check · The old manifesto section "Frei, für immer" says advertising is the price for everyone else; the tone needs checking; the new "Offen, ohne Werbung" text landed as a149e9a1
- [ ] 21.12. Mark the pre-release sections of the release-line cut as fallback only · the first sections and the last one read as the rule for all kernel repos; headings must say fallback only
- [ ] 21.12. Markdown view converts on open and parses on save · Structure is the one truth; markdown is a view that converts on open and parses on save; conditions: stable text after first save, unknown markdown kept as raw part, comments and colours not lost
- [ ] 21.12. Menu cards in the central checklist · 38 menu cards to check against the owning repos' history and finish if not done
- [ ] 21.12. Name wave: decisions_v1 in ADR 0087 to become contract "decisions" · Lines 112, 121, 134, 186 and 298; per ADR 0045 no version suffix
- [ ] 21.12. Naming and gate checks run on a dry-run only · the naming dry run is not a write run: gaps, binary names and the file types the write mode skips are unproven
- [ ] 21.12. Naming scheme: sounds has no keyword · S11: the sounds package has no keyword in the naming scheme
- [ ] 21.12. New ADR for the description and runner model (including the compute job and the browser as a runner); the follow-ups to ADRs 0094 and 0105 landed, the own ADR was left out on purpose · Open decision record.
- [ ] 21.12. OKF tool "fs-okf generate" and the regeneration of 33 interim repo pages · command with the origin heads as key, a workflow spec, a card for the missing module command
- [ ] 21.12. OKF tool plan · the OKF tool plan was approved; its check and generate parts are interim workflow specs with cards, and the crates.io line still needs work
- [ ] 21.12. OKF wiki pages for landed repos · OKF pages for the drawing, broadcast, fs-okf, maps, picture, writers, resource modules and the ADR 0051 rule page; regenerate with fs-okf generate when it exists
- [ ] 21.12. Old feature dossiers: table columns "Function, Seen, Note" turn red with the new gate · Add column "our module for it"
- [ ] 21.12. Old repo names in documentation and READMEs · about 284 hits in 70 READMEs and 1846 hits in 235 documentation files; the todo and temp folders are delete candidates and must be cleaned before renaming
- [ ] 21.12. Old-name baseline waits for the rename · the old-name baseline of the OKF check waits for the rename
- [ ] 21.12. Origin access: gh api as a subprocess, or an HTTP crate with a token · Lean: gh subprocess (CI has gh preinstalled) (decision needed)
- [ ] 21.12. RAW decoder candidates · find licence-clean RAW decoders not under the LGPL or GPL, record candidates, card stays open
- [ ] 21.12. Redirect for old German links · Old German links answer 404; accepted for now; a catch-all redirect only if a decision asks for it
- [ ] 21.12. Replace German-only documentation tools · The German-only tools (document sync, move rules, archive folder) go into the Python inventory and are removed or replaced
- [ ] 21.12. Replaced points not named in the settings-server amendment · the amendment does not say which earlier text it replaces: the adapter location and the crate location in the header
- [ ] 21.12. Resolve ADR 0076 against the ADR 0087 addendum · The rule "event goes to fs-history" (ADR 0076) conflicts with the rule that EconomicEvent goes to resources (ADR 0087 addendum); settle it with an addendum as in the PM cut section 4.2
- [ ] 21.12. Review checklist lines still unticked · the review verdict is NO and no checklist line is ticked; the documents amendment check stays open until the correction
- [ ] 21.12. Review sections missing in settings-server amendment · the amendment misses the gate rules, the list of what does not go in, the reason for the settings file format, a tense fix, the documents amendment's scope, and the service file name is open
- [ ] 21.12. Rewrite or translate German documents and move open checklist items into each repo · covers components, decisions, talks, research, todo and temp notes (about 500 files), and the German central checklists
- [ ] 21.12. Rule page for the Windows MSI install decision (ADR 0051 addendum) · machine-wide install by default, per-user only with a warning; no page names it yet
- [ ] 21.12. Rule pages checked against the project rules file: anchors check plus sampling of one in ten · Anchors check runs as a local step, not in the public CI (decision needed)
- [ ] 21.12. Rule, role and term pages · pointers to the rule sections of the main rules file and the role and term pages, no copies
- [ ] 21.12. Settings slice of the knowledge bundle · Repos for settings and the settings module, the standard settings page and the documentation page "Settings: what you can change and how"
- [ ] 21.12. signing.md correction and installed.toml · Two cards at the top of the list: correct docs/signing.md and check installed.toml
- [ ] 21.12. Source code stays character-true · Program source code keeps its exact characters; the structure rule applies to documents only (decision needed)
- [ ] 21.12. Spelling: unify license and licence · S12: pick one spelling across the docs
- [ ] 21.12. Standard proposals page · Publish what works as standard proposals on a page "Our standard proposals"
- [ ] 21.12. Step S13 ADR notes 0009, 0094, 0105: wording done 06.12 in a notes file; open: the work-in step (German, numbers G1 to G5) (started)
- [ ] 21.12. Stock of the old documentation · about 12,000 markdown pages, mostly under a temporary folder; each page kept, rewritten or deleted, outdated pages deleted
- [ ] 21.12. Stop recreating German docs output · The decision generator, the folder test script and the git ignore file still refer to the German docs folder; remove that output and prove the strict docs build leaves no German site folder
- [ ] 21.12. Use the external OKF validator crate behind our own trait; confirm licence (crates.io licence field empty) and a Windows build · Our own checks stay in the tool and run beside it (decision needed)
- [ ] 21.12. Vault open cards · Open cards for the vault feature list: KDBX specification and its licence, WebAuthn level 3, Passbolt, 1Password, Bitwarden's multiple vaults, menu tree per model, and the leak-check k-anonymity note (not verified against a standard)
- [ ] 21.12. Weekly digest generated from boards · Wiki page of what was ticked this week, generated from the boards
- [ ] 21.12. Wiki always current, English version later · The documentation wiki must always be current; the English version of the documentation maybe later
- [ ] 21.12. Wiki link from the repository page to its board · The generated repository page shows the open count and links to the board
- [ ] 21.12. Wiki page type conflict · the wiki names AS2 Page, the technical notes name Article; to resolve (decision needed)
- [ ] 21.12. Workflow flows package page waits for a push · The package page and demo path wait for the first push of the workflow-flows repo (empty on origin)
- [ ] 21.12. Workflow name fix in the ADR 0107 draft: module is fs-module-workflow, not the older plural name fs-modules-workflow
- [ ] 21.12. Write path has no ADR · Nothing describes the write path (FormWrite, WriteRefused, fire): write an ADR or a conventions section (from report BERICHT-g1)
- [ ] 21.12. Wrong reference and stale open item in documents amendment · the amendment points at the wrong rule of an earlier amendment; the open item for the text module names are confirmed and must be stated as confirmed
- [ ] 21.12.2026 When `fs-kernel-types` branch `unreviewed/synonyms-1` lands: change the synonym rule and term pages from "planned, in review" to the released version and set `status` after checking them against the code.
- [ ] 21.12.2026 Rule page `knowledge/rules/three-roles.md` points to `conventions/coding.md` section 2b: decide with the advisors the form of `sources.resource` for convention sections (same open question as for `CLAUDE.md#<section>`).

## Cards from the old central list (audit 23.12.2026; triage by the owner)

### Board, run, effort (5)
- [ ] Build in this order: installer, settings, calendar, groups, documents; settings must also install and set up Kanidm, Stalwart and Zentinel.
- [ ] Build the download page for first installation: a button for freesynergy-release.noarch.rpm, the install command beside it, and the visible key fingerprint.

### Chain forms/scaffold (V0, 1)
- [ ] Close the rest gap (coarse frequency, same millisecond) using PRF IDs.
- [ ] M6: Move `docs/worker-protocol.md` to fs-documentation and rewrite it on the M3/M4 commands, with no Python example and no USD.
- [ ] Close PP-1 to PP-4 of the person service review: installed service beats the dev build, Windows search test, pin fs-trusted-path to a released version, end-to-end restart test.

### Checks before V1 (8b)
- [ ] Resolve the conflict between ADR 0076 and the ADR 0087 addendum (EconomicEvent moves to fs-resources) as the addendum states.
- [ ] Add fs-module fake and conformance as dev-dependencies in doors/features.toml for the 0.6.0 bump, landing with branch unreviewed/ib-1-doors-list.

### Components (4)
- [ ] Do not cite ADRs 0106–0108 as landed in drafts; they exist only on branches or locally.

### Converting every program (blueprint and forms, no own code)
- [ ] ADR-0105: Write the ADR 0105 addendum: the browser is another runner, but not a launcher (it loads pages by URL); one sentence.
- [ ] Add an "our module for it" column to the feature dossiers (`Function | Seen | Note`) so that they pass the new gate.
- [ ] Pin the actions in fs-documentation deploy.yml to full SHAs, as check.yml already does.

### Inventory: objects instead of if (02.12.)
- [ ] Update the install guide: give the fingerprint 16A4…A1904342 for comparison, state that the release RPM is secured only over HTTPS, and that dnf asking twice is no error.

### Later / parked (9)
- [ ] Add the backup building block fs-backup based on `rustic_core`, as already planned in ADR 0071 layer 3 and ADR 0097 M6.
- [ ] Make the backup building block independent of the operating system.
- [ ] Add the window between daily deletion and weekly key run (up to 7 days, file and key readable) to help chapter 'Wenn Gefahr kommt' per ADR 0108.
- [ ] VG-0h: Write the help chapter 'Wenn Gefahr kommt' and one-time explanations in German and English (MF2), without a slot.
- [ ] After real users exist, add data migration for blueprint changes.
- [ ] S13: Finish ADR addenda 0009, 0094 and 0105: wording is ready; the work-in step with items G1–G5 is still open in stage 2.
- [ ] Keep the idea of connected worlds (identity, appearance, inventory; weaknesses in assets and trust) as a note only, no work now.
- [ ] Write one paragraph on push relay and background handling into the iroh and notification cut (R8 of the iOS risk list).
- [ ] Contact WordCraft/ArtCraft once we have something presentable; take structure only, never code, names, marks or logos.
- [ ] Owner step: file an issue from your personal profile asking blinc_game_kit to add its missing LICENSE file (Cargo.toml says Apache-2.0).
- [ ] Give the circuit-board program its own module, with a route-finding lib for wires around obstacles, also reused for lines in workflow sketches and draw.

### Leftovers (11)
- [ ] Decide: add the patterns 'Queue-based Load Leveling', 'Proxy' and 'Mediator' to coding conventions §2, or keep only 'Data structure' and 'Capability object'.
- [ ] Decide the topic order without a cut: existing-program match with search, backup, self-update, vault stage 2, translations, tutorials; later items are programs.
- [ ] Aim: users and AIs work only through our program; later, a GitHub program lets an AI act via MCP with the user's account, never seeing keys.
- [ ] LLM-module: Decide later: cut the LLM module, linked from the caelum.rs repository; it is a program or module, not a scaffold.
- [ ] Build lib fs-lib-search after K-B2: a composite over search sources with time, count and cancel budgets, RRF rank merging and duplicate removal by AS2 id.
- [ ] Decide questions 32–34 first, then build an OpenSearch 1.1 adapter for the open scope (no crate found) and module `search` after K-B4.
- [ ] Build lib fs-lib-backup: a `BackupEngine` facade over `rustic_core =0.14.0` with local and SFTP targets (russh, port 23), not rustic_backend or opendal, plus a `probe` check.
- [ ] Build module fs-module-backup after K-: plans, vault-referenced targets, profiles for people, servers and own, RFC 8984 schedule, and run log in AS2.
- [ ] Write the ADR 0071 addendum: 'each module' instead of 'each program', a logical deduction instead of a DB file, and SFTP port 23 with a sub-account per owner.
- [ ] Build program fs-backups as a data package after K-: preview, search in backups, restore single objects, cleanup preview; answer questions 36–38 first.
- [ ] M1: Before pinning, check the searxng-client 0.1.0 crate: dependencies, licences (no GPL or AGPL), Windows build, response fields; otherwise use searxng (slundi).
- [ ] M2: Check whether a crates.io rank-fusion crate exists for RRF; if not, implement `fuse_rrf` as a pure function in fs-lib-search::merge with k and weight per source.
- [ ] M3: Build lib fs-lib-search-searxng: an adapter from SearxngSource to the search port, returning AS2 Page results with size and time limits and a recorded-response test.
- [ ] M4: Build module fs-module-searchsource: a person's internet sources as AS2 services with add, list, update, remove and test; keys only as vault references.
- [ ] M6: Later, add only official-API adapters: Brave API (own key, no cache), MediaWiki/Wikidata, Nominatim (1 per second, cache required), and OpenSearch (K-B8).
- [ ] M7: Owner step: file an issue on metasearch-rust from your personal profile, saying its LICENSE file is missing (crates.io says MIT); copy block prepared.

### Leftovers of 16.12. (wind-down)
- [ ] MAP-10: Build fs-module-track for track recording: person-started only, never auto-sent, encrypted before V1, privacy zones, elevation chart; blocked by position source and MAP-8.
- [ ] MAP-11: Build fs-module-route for routing: profiles as data, one engine behind a trait as a connection source, GTFS format package for transit; offline routing last; blocked by MAP-1.

### Mandatory parts of every program (3)
- [ ] Add the data program (spreadsheet) to the connection inventory and program list; do not build it now.
- [ ] Write the addenda to 10 ADRs (0097, 0086, 0096, 0098, 0099, 0100, 0061, 0024, 0101, default_data_dir) and E8 "facet = frontend".

### New programs (composed of modules)
- [ ] Re-scope the marketplace as a frontend program over resource data, technology secondary; realign ADR 0075/0087 with the user first.
- [ ] Add an ADR 0104 addendum: a row's owner is a person or a group, and the planning server driver uses one store per instance.
- [ ] Write the ADR 0104 addendum on owner (person or group) and one store per instance, together with the vault owner-group point.
- [ ] For each reference app, write two checklists (module and frontend) covering components, theme, menus with right-click, animation, sound and states, plus a comparison sheet.
- [ ] Clean up the documentation to the agreed target structure, update README links to the new organisation, and review about 4400 pages.

### Programs (6)
- [ ] Rename the old `decisions_v1` references in ADR 0087 to the contract name `decisions`, per the naming rule of ADR 0045.
- [ ] After V1: build the fs-invoices program (invoices and evaluations), first international, then national standards.

### Rules and decisions of 27.11. (8a)
- [ ] Publish feature checklists: each program's list from its features file is the single source, shown in README and help, generated not duplicated.
- [ ] Build fs-lib-proxy (transfer resolution by LQFB rules) and fs-lib-sortition (adapter around the `sortition` crate, experimental, not audited); start with k-of-n selection without quotas.
- [ ] Decide: approve or revert the second ADR 0076 wording change ('decision 8' to 'E8'), and review points S3 (MPL/EPL group in coding.md §4a) and S4 (UCUM).
- [ ] Add the lint-table check to coding.md §8 (non_exhaustive, line 117), which is missing (review point S9).
- [ ] Build channel K2 as port `call` in fs-plugin-livekit, with the key only from a vault lease (depends on TS-1); no egress or ingress.
- [ ] Build channel K3 as fs-lib-call-media inside the media runner, with microphone and camera permission behind ScreenPermit, and Windows CI in the same work package.
- [ ] Read the LiveKit self-hosting and media E2EE docs, the webrtc-sys and libwebrtc build question, and Element Call linking docs, and note the facts.
- [ ] Correct the IoT facts file: CSA address, connectedhomeip and mqttbytes licences, TD 2.0 and WoT 1.1 status, and SenML RFC 8428.
- [ ] Read the CSA terms behind 'I Agree' (Matter/Zigbee spec), the SAREF licence, the SenML wording, and Home Assistant entity-domain and automation-mode docs.
- [ ] Decide with legal review: GStreamer runner licensing, codec patents (AV1, H.264), GPL plugins, VST3 SDK and MIDI 2.0; agents do not decide these.
- [ ] Read the Kdenlive and Mixxx manuals and the RTMP 1.0 specification, and fill the gaps in the media-plan facts file.
- [ ] Check ArtCraft's closed formats (AEP, FLA, INDD, DWG, CDR, Affinity, Figma), codec patents and licences with legal review before any takeover.
- [ ] Write a new ADR on the description and runners (compute tasks, browser as runner); addenda 0094 and 0105 have landed, the own ADR was left out on purpose.
- [ ] Build the format packages: each import or export becomes a loadable `fs-format-<name>` package that explains file types, targets and losses.
- [ ] Propose a table of repo to controller based on the current pipelines, then record it in CONTROLLER-RULES.md.
- [ ] Decide whether HarmonyOS becomes a further operating system target; it would mean one more adapter set (windows, files, packages).
- [ ] Add the manifest sentence that we measure how the server is doing, never what people do, and name the feature HEALTH, not telemetry.
- [ ] Check, unproven so far, whether GitHub redirects survive the repo rename for cargo git dependencies, whether a deb is built, and how often v0.0.14 is installed.
- [ ] Decide whether one content is shown in many arrangements (document, presentation, table, drawing), split into content, arrangement and layout layers.
- [ ] Build the presentation first as a sequence of references to what exists, free slides later; for IoT, finished devices and energy first, then self-built ESP/MQTT.
- [ ] Write the cut for content, arrangement and layout (projection pattern) against draw, data and documents, after market step M1; read-only, 60 minutes.

### Scaffold and blueprint (2)
- [ ] Use the name `fs-module-workflow` in the ADR 0107 draft; start W-0 and W-2 only after the answer to question 68 (YAML exception).
- [ ] Write two ADRs: "Program without build" and "Module resolution and signature" (Sigstore from CI).
- [ ] Decide: how fs-update connects to the one host (ADR 0105, open point 9).
- [ ] Make the update hook check the exit code, not only the probation time, and read a crash marker at next start.
- [ ] Write an ADR: any process under a person's uid counts as that person; `mcp --as <name>` never takes the actor from argv.
- [ ] Clean up the ADR citations after a quote check (G4), e.g. 0069 default setting, 0094/0097 fs-starter location, 0062 vs 0068 packages in git.
- [ ] Write the ADR "Standard for components" (draft in ENTSCHEID-zeichnen §7) in fs-documentation.
- [ ] Apply the review changes to the settings-server ADR addenda in fs-documentation, including the 0100 note and a clearer "no longer applies" sentence.
- [ ] Map each open-features section to its program (read only, with line evidence) as the first tag step.
- [ ] Order the work: installer and catalog visible first (INST-7 to INST-10), then update (UPD chain), then session, help and MCP; Windows after Linux.
- [ ] Land the 0.N.x version-scheme docs from branch `unreviewed/versionen-statt-pins` in fs-documentation, for all libraries; tick only after landing.
- [ ] Keep the paper cuts S1 (local database to server reconciliation) and S2 (saga in a workflow run) as design only; no code yet.
- [ ] Write the ADR proposal "program = bundle, base contracts, pattern rule" after stage 1, for the user to accept.
- [ ] Add the note "superseded by ADR 0104 E2/E3" to section D of the program-as-bundle review note.
- [ ] Decide: whether programs become one host bundle (no repo, binary or client each); for now keep one scaffold and forms per program.

### Up front (8e, 02.12.)
- [ ] Raise the MSRV floor from 1.89 to 1.95 in one step for all repos, after R-7 and before GT-3; align fs-packages-engine gix with fs-git.
- [ ] CV-13: Make the 3D catalog choose the component, not the module (fs-kernel-scene-stage, interfaces 0.7.0).
- [ ] Finish MK-1 `fs-kernel-rights`: full Opus security review, Cargo.lock, push and land after rpc 0.6.0; decide the owner-change question before MK-10.
- [ ] Build `fs-format-xliff` (XLIFF 2.x) after TA-0 and TA-6 as an Opus-reviewed line; also TA-11 forms and diff component after TA-3 and TA-9.
- [ ] TA-7 first step: check `bilingua-xliff` 0.10 and `xliff2` 0.0.17 against XLIFF 2 and the OASIS examples, reading and writing, before any own fs-lib-xliff.
