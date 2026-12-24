---
type: Playbook
title: "Cleaning up build folders, branches and docs"
description: "The cleaner for throw-away build targets (cleanup-targets, modes dry-run, apply, worktree, auto), what it covers, and its two sibling cleaners."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/840eba7e/workflows/cleanup-targets.toml
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/840eba7e/data/cleanup-targets.toml
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/workflows/branches-cleanup.toml
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/workflows/docs-cleanup.toml
x-verified-scope: "read from fs-tool-release main 840eba7e (workflow header and data/cleanup-targets.toml); the interim script is kept outside git and was not re-read here; the delete totals come from the strategy report of 15.12.2026"
---

# Cleaning up build folders, branches and docs

## The build-target cleaner

Workflow `cleanup-targets` (release line 0.0.18, fs-tool-release main 840eba7e) removes the throw-away cargo `target` folders of finished runs. Since 15.12.2026 it covers EVERY cargo target folder on the machine, not only the shared build root:

- **Found by marker:** the topmost folder under the project folder of the machine (same disk only) that holds a `CACHEDIR.TAG` saying "created by cargo".
- **Found by name:** a folder named like a target folder (data `target_names`, default `target`, `target-*`, `target[0-9]*`) that also has a cargo-like layout (`debug`, `release` or `.rustc_info.json`).
- **Never deleted:** anything else (sources, reports, logs, worktrees, `.cargo`, `.rustup`, sccache), symlinks, folders holding `.git`, `Cargo.toml` or `src`, folders whose newest file (depth 3) is younger than the minimum age, folders a process works in (cwd, command line or `CARGO_TARGET_DIR` of cargo, rustc, rustdoc, build slot, bash), and folders with a held `.cargo-lock`.

The thresholds are data, not code: `data/cleanup-targets.toml`, profile `default` (start at 70 % disk use, stop below 60 %, minimum age 60 minutes, the name patterns). The profile is chosen by `CLEANUP_PROFILE`.

The workflow steps are module commands (find-targets, check-busy, check-age, delete, log, done). The commands the files, processes, logs and settings modules still lack are written as cards in the workflow header; until they exist an interim bash script (kept outside git) carries out the steps. Its caller is the build slot helper, automatic, at most every 10 minutes, never blocking a build. Its modes are `dry-run`, `apply`, `worktree` (after a branch landed: only that worktree's folder) and `auto` (the threshold run).

State on 15.12.2026 (reported by the strategy, not re-checked here): the log held 1204 delete lines since 25.11., about 8168 GB deleted in total.

## Sibling cleaners

- `branches-cleanup`: builds the LIST of branches, clones and build folders to remove. Agents delete nothing; the delete commands exist only as text in a script the user runs (default `--dry-run`). It is a specification; a real run is not proven.
- `docs-cleanup`: the incremental tidy-up of fs-documentation (machine check first, AI only for changed topics).

Related: `data/msrv.toml` (the one minimum Rust version of every repo, floor 1.95; the gate step msrv turns red below it) landed with b11209c4. See also [A rename moves the thing and fixes every reference](../rules/renames.md).
