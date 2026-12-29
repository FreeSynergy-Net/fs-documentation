## 2026-12-23

- Rule 6a: `conventions/coding.md` sections 2 and 2a and the pages rename-run, rename-wave and jscalendar-one-package now follow CLAUDE.md §7a.2, §7a.8, §7a.12 and §7a.13 (objects for open sets, text objects, replace never wrap, no pointer crates).
- Rule 6a: `conventions/coding.md` after the reader check: new paragraphs (tell, do not ask; extend by delegation; profiles not level enums; no primitives, nothing hard-coded), the Registry and Factory rows, section 7 in English with the Rust rules gate, section 8 reduced to the current registry rule (the 2026-11 addenda removed), section 9 without the program repo.

## 2026-12-22

- Rule 6a: new Repo page fs-kernel-objects (renamed from fs-objects; 0.4.0 `activities.command` schema 7; 0.5.0 on fs-types 0.2, tag v0.5.0 on 346de060, in the registry), read from origin main.

## 2026-12-21

- Rule 6a: new Repo page fs-connection-mcp (new repo, first commit 027ee81, no code); decision ai_access: switch is `fs.mcp.enabled`, the card is on fs-tool-release `main` (e313019e).
- Rule 6a: new Repo page fs-module-builds (step B1 of the build queue, landed on main 5da3e4d6, not released), read from origin main.
- Rule 6a: rule page for `conventions/coding.md` section 2b (three roles); term page "synonym" and rule page "names are full words, short forms are synonyms" (planned, in review: not claimed as released).
- Rule 6a: new Repo pages for fs-installer, fs-lib-appstream, fs-module-packages and fs-module-catalog, read from origin main.

## 2026-12-15

- Round 10 (rule 6a): pages for picture (PI-1a to PI-1d), map (MP-1 to MP-3), writers (main 81c1b204) and resource (main 803a5062) brought to the landed state; each names its head sha.
- Round 9 (rule 6a): new Repo pages for map, resource, picture, tiles, geo, delivery and broadcast; pages for sun, calendar systems and files re-read from origin (the files code is now on `main`); rule page for the Windows MSI addendum of ADR 0051 (accepted 15.12.2026).

## 2026-12-14

- `repos/fs-module-document.md`: first work (slice D1a) on a branch of the repo.
- Decisions added from the notes of the person module owner (names route, facts seat-only, AI actors) and of the workflows program; the actor name of the second pass reworded neutrally.
- `playbooks/launcher-per-data-program.md` added from `fs-release` commit 8cf115a4 (the mechanism is read at origin).
- Round 3 (rule 6a): `repos/` now 17 pages (workflow module, workflows, workflow flows, starter, files, document, table, drawing, board, writers, data, draw, document library, files program); `decisions/` 4 pages (drawing and whiteboard, table module, foreign adapters, base kinds); `terms/rename-map-0-7-0.md` (crate names, first 40 of 95 rows). Not verified on origin: the 73 flow files and the demo path (the flows repo is empty), the launcher rule (no source found), the branch for the workflow package kind.
- `rules/` (17 pointers to CLAUDE.md sections) and `roles/` (6 pages) added; the licence fact of the capture repos resolved from their LICENSE files; capture Repo pages `verified` after a second pass against origin.
- First seed: root `index.md`, `types.md`, `repos/` with the capture pilot pages (generated from origin). Written with the help of an AI assistant (Claude).
- Round 5 (rule 6a): `decisions/artcraft-gap-table.md` added (gap table, existing crates checked first).
- Round 5b (rule 6a): `repos/fs-module-recipe.md` added.
- Round 5c (rule 6a): table repo page and decision updated with the T1-a branch and its findings.
- Round 5d (rule 6a): AI actors decision page updated to person next/0.7.0 7b6bdeac.
- Round 5e (rule 6a): fs-module-drawing page updated with slice D1 (b03a0952).
- Round 5f (rule 6a): fs-draw page: branch p1-description (2a3ed17).
- Round 5g (rule 6a): fs-draw page: conditions K1/K2 of the review.
- Round 6 (rule 6a): pages for table, data, whiteboard, board placement kinds.
- Round 7 (rule 6a): terms profile, rename wave, design cuts list.
- Round 8 (rule 6a): 14 repo pages (weather family, rest, activity adapters, frontend builder, recipes, marketplace, movies, module movie).
- Round 7b (rule 6a): playbook cleanup-build-targets (cleanup-targets v0.0.18, branches-cleanup, docs-cleanup).
- Round 7c (rule 6a): rule page renames (no symlinks, ideen -> ideas).
- Round 7d (rule 6a): cleaner playbook refreshed to fs-tool-release 8eff63f1 (every cargo target folder covered, thresholds as data, msrv floor).
- Round 11 (rule 6a): rename rule page: the ideen -> ideas move is done (no symlink).
- Round 12 (rule 6a, branch okf-round9): Repo pages for fs-kernel-forms, fs-kernel-components, fs-module-survey; rule page blinc-boundary and Known gap sections (starter, forms, components); state updates for delivery, geo, tiles, sun, calendar-systems, picture, drawing, document, recipe at origin heads of 15.12.2026.
- Round 13 (rule 6a): decisions ai_access, classification, read_sheet; status lines of 21.12.2026 on workflow, components, forms repo pages and the synonym term (synonyms: on main, unreleased).
- Round 14 (rule 6a): four Rule pages of 21.12.2026 (typed parameters, everything is an object, object/value/variant/profile, classification); fs-connection-mcp blocker wording.
- Round 15 (rule 6a): nine Decision pages of 22.12.2026 (shared object words, actor graph, media content, module kit, sheet-only module start, public reach and landing route, rename run, jscalendar); release-state term; rename-wave section for the STRATEGIE-START rename.
- Round 15 (rule 6a): term page shared-values (types release 0.2.1); design-cuts list line.
- Round 16 (rule 6a): decision vault-typed-secret-and-prompt (typed secret contract, own pinentry session and its ending).
- Round 17 (rule 6a): decision kernel-diet-and-waves (draft; decided in principle, nothing moved yet).
- Round 18 (rule 6a): decision object-state-words (the seven standard state words; the clash with State::is_locked ruled: it becomes is_disabled).
- Round 19 (rule 6a): decision profile-and-variant (profile = same object with other values, linked; variant = a different object of its own; the test; the person structure).
- Round 20 (rule 6a): pattern page registry-pattern (the five words, revision, entry log, write rule as data, live view; draft).
- Round 21 (rule 6a): pattern page trunk-and-branches (root contract fs-core-<family> in the core, one branch repo per real family, root answers away fail-closed; names fs-core-os, fs-core-connections, fs-core-operator; the object family repo is fs-core-object, its root crate rename is still open); a search of the repo found no page that still names fs-os-root, fs-os-contract, fs-connection-root or fs-operator.
- Round 22 (rule 6a): five decision pages for the facts since 27.12.2026: crate-registry-sparse-index, trunk-family-names, module-unit-one-transaction, guard-human-only-words, not-built-notice-kind.
- Round 23 (rule 6a): four decision pages of 29.12.2026: one-name-repo-crate-object, no-migration-musts-stays, fs-os-linux-cut, os-fake-ci-gap; trunk-family-names and the trunk-and-branches pattern updated (trunk names plural, state of each rename).
- Round 24 (rule 6a): decisions format-characters-one-list and release-protection (what protects a release now that the click gate is gone); the session labels are dropped from all rounds of this log and from five older pages.
- Round 25 (rule 6a): provenance sweep: the session labels in the `by` of generated pages and check lines are renamed to processes and roles (44 pages), one rule line in the index; no branch name in a decision page.
