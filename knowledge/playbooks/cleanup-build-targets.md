---
type: Playbook
title: "Cleaning up build folders, branches and docs"
description: "The cleaner for throw-away build targets (cleanup-targets, modes dry-run, apply, worktree, auto), what it covers, the gap, and its two sibling cleaners."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/workflows/cleanup-targets.yaml
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/workflows/branches-cleanup.yaml
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/workflows/docs-cleanup.yaml
x-verified-scope: "read from the workflow header (cleanup-targets v0.0.18) and from the machine facts reported by the strategy on 15.12.2026; the script itself lives in the project scratch folder (.scratch/cleanup-targets.sh), not on origin, and its log (.scratch/aufraeumen/auto.log) was not re-read here"
---

# Cleaning up build folders, branches and docs

## The build-target cleaner

Workflow `cleanup-targets` (v0.0.18, in fs-tool-release) removes the throw-away `target/` folders of finished runs. The script behind its steps is `.scratch/cleanup-targets.sh`. Every worktree has ONE build folder at `<root>/<repo>/<worktree>` under `.scratch/target` (set by the build slot helper through `CARGO_TARGET_DIR`); one shared compiler cache (sccache) serves all of them. Sharing one folder between worktrees was checked and rejected: cargo locks the folder and branches change the same artifacts.

| Mode | What it does |
|---|---|
| `dry-run` | Lists what would be deleted; deletes nothing. |
| `apply` | Old mode: top folders carrying a cache tag, older than a day. |
| `worktree` | After a branch landed: only `<repo>/<worktree>`. Refused for `..`, absolute or foreign paths, symlinks, and while cargo, rustc or a build slot works there. |
| `auto` | From 70 % disk use, deletes the oldest folders at level `<repo>/<worktree>` until the disk is below 60 %. Only under `.scratch/target`, only folders at least 60 minutes old, never clones, sccache or anything else. Log: `auto.log` in the cleaner's log folder (today `.scratch/aufraeumen`, see Names). The build slot helper calls it by itself, at most every 10 minutes, without blocking the build. |

State on 15.12.2026 (reported by the strategy): the log holds 1204 delete lines since 25.11., about 8168 GB deleted in total.

## Names (reported by c2 on 15.12.2026, on a branch, not landed)

Branch `unreviewed/cleanup-targets-cover-r1` (f12ac92e) in fs-tool-release changes the names and the coverage; until it lands, the text above is the state of `main`.

- Workflow steps: find-targets, check-busy, check-age, delete, log, done.
- Thresholds are data: `data/cleanup-targets.toml` (profile default 70 / 60 / 60: start percent, target percent, minimum age in minutes).
- Folder `.scratch/cleaning` replaces `.scratch/aufraeumen`; scripts `cleaning.sh`, `cleaning_classify.py`, test `test_cleaning.sh`. The script `.scratch/cleanup-targets.sh` is interim.
- Separate branch `unreviewed/msrv-floor-data` (a2add225): `data/msrv.toml`, floor 1.95.

## Gap

Sessions that build OUTSIDE `.scratch/target` (c2, c3 and c4 with their own target folders, 1 to 2 TB on 15.12.2026) are not covered by `auto`. It stays open until those builds go through the shared root or the cleaner learns their folders (the branch above is the cover attempt); a card is in the central checklist.

## Sibling cleaners

- `branches-cleanup`: builds the LIST of branches, clones and build folders to remove. Agents delete nothing; the delete commands exist only as text in a script the user runs (default `--dry-run`). It is a specification; a real run is not proven.
- `docs-cleanup`: the incremental tidy-up of fs-documentation (machine check first, AI only for changed topics).

`cleanup-targets` stays the flow for the build targets of finished runs.
