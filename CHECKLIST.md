# Checklist: fs-documentation

These are the open items for this repo.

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
- [ ] Settings slice: repos fs-settings and fs-module-setting, standard `settings`, doc page "Settings: what you can change and how".
- [ ] Stock of the old documentation: keep, rewrite or delete per page (outdated is deleted).
- [ ] Later: an OKF import/export format module for the wiki and writers programs.
- [ ] Findings from the bundle pages, for the owning repos (a card in each repo's own checklist): `fs-files` and `fs-draw` hold Rust crates (replaced by the new description-only programs); `fs-data` has a `CLAUDE.md` at its root; `fs-files` says version 0.0.11 in Cargo.toml, 0.0.10 in the README and tag v0.0.9; checklists of `fs-module-workflow` and `fs-kernel-starter` contain internal words (question numbers) in a public file.
- [ ] Bundle: workflow flows package page and the demo path wait for the push of the `fs-workflow-flows` repo (empty on origin).

Prepared with the help of an AI assistant (Claude).
