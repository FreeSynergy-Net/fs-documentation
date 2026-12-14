# Checklist: fs-documentation

These are the open items for this repo.

- [ ] ADR 0011: add the same one-line English status as ADR 0002 ("docs/de removed on 14.12.2026 (PR #2); English is the only documentation language").
- [ ] `scripts/gen_decisions.py` (lines 21 and 25) still writes `docs/de/decisions`, `scripts/test_folder_indexes.sh` (line 33) copies it, and `.gitignore` (line 35) lists it: drop the German output so `docs/de` is never recreated, then re-prove that `mkdocs build --strict` after `gen_decisions.py` leaves no `site/de`.
- [ ] German-only tools (`scripts/doc_sync.py`, the move rules, `scripts/_archive`): list them in the Python inventory and remove or replace them.
- [ ] Old `/de/` links now answer 404: accepted for now; add a catch-all redirect only if a decision asks for it.

Prepared with the help of an AI assistant (Claude).
