---
type: Playbook
title: "Cleaning up build folders, branches and docs"
description: "The cleaner for throw-away build targets (cleanup-targets, modes dry-run, apply, worktree, auto), what it covers, the gap, and its two sibling cleaners."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/8eff63f1/workflows/cleanup-targets.yaml
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/8eff63f1/data/cleanup-targets.toml
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/workflows/branches-cleanup.yaml
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/workflows/docs-cleanup.yaml
x-verified-scope: "read from the workflow header (cleanup-targets v0.0.18) and from the machine facts reported by the strategy on 15.12.2026; the script itself lives in the project scratch folder (.scratch/cleanup-targets.sh), not on origin, and its log (.scratch/cleaning/auto.log) was not re-read here"
---

# Cleaning up build folders, branches and docs

## The build-target cleaner

Workflow `cleanup-targets` (release line 0.0.18, fs-tool-release main 8eff63f1) removes the throw-away cargo `target` folders of finished runs. Since 15.12.2026 it covers EVERY cargo target folder on the machine, not only the shared build root:

- **Found by marker:** the topmost folder under /srv/FreeSynergy (same disk only) that holds a `CACHEDIR.TAG` saying "created by cargo".
- **Found by name:** a folder named like a target folder (data `target_names`, default `target`, `target-*`, `target[0-9]*`) that also has a cargo-like layout (`debug`, `release` or `.rustc_info.json`).
- **Never deleted:** anything else (sources, reports, logs, worktrees, `.cargo`, `.rustup`, sccache), symlinks, folders holding `.git`, `Cargo.toml` or `src`, folders whose newest file (depth 3) is younger than the minimum age, folders a process works in (cwd, command line or `CARGO_TARGET_DIR` of cargo, rustc, rustdoc, build slot, bash), and folders with a held `.cargo-lock`.

The thresholds are data, not code: `data/cleanup-targets.toml`, profile `default` (start at 70 % disk use, stop below 60 %, minimum age 60 minutes, the name patterns). The profile is chosen by `CLEANUP_PROFILE`.

The workflow steps are module commands (find-targets, check-busy, check-age, delete, log, done). The commands the files, processes, logs and settings modules still lack are written as cards in the workflow header; until they exist an interim bash script (`.scratch/cleanup-targets.sh`, not in git) carries out the steps. Its caller is the build slot helper (`.scratch/build-slot.sh`), automatic, at most every 10 minutes, never blocking a build. Its modes are `dry-run`, `apply`, `worktree` (after a branch landed: only that worktree's folder) and `auto` (the threshold run).

State on 15.12.2026 (reported by the strategy, not re-checked here): the log held 1204 delete lines since 25.11., about 8168 GB deleted in total.

## Sibling cleaners

- `branches-cleanup`: builds the LIST of branches, clones and build folders to remove. Agents delete nothing; the delete commands exist only as text in a script the user runs (default `--dry-run`). It is a specification; a real run is not proven.
- `docs-cleanup`: the incremental tidy-up of fs-documentation (machine check first, AI only for changed topics).

Related: `data/msrv.toml` (the one minimum Rust version of every repo, floor 1.95; the gate step msrv turns red below it) landed with b11209c4. See also [A rename moves the thing and fixes every reference](../rules/renames.md).
