---
type: Repo
title: "fs-module-builds"
description: "The build queue module: every build or check is a run object; one queue runs N pipes; one answer with every diagnostic; also served over MCP."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-builds
tags: [build, queue, mcp, module]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-builds/blob/5da3e4d6/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-builds/blob/5da3e4d6/CHECKLIST.md
generated: {by: "process:okf-build-queue-b1", at: "2026-12-21T03:30:00Z"}
---

# fs-module-builds

## What it is

The build queue. A build or check is a run object that anyone can list. One queue runs N pipes (a setting); the pipes are the same `build.lock.N` lock files `build-slot.sh` uses, so old and new callers share one slot budget. One cargo call per run with `--keep-going`; the JSON messages are read by the crate `cargo_metadata`; the same message from two targets is listed once; the answer leads with the counts, then every error, then every warning, sorted by file and line; the full log is a file in the log folder of the queue. Releases are still built only by the CI.

## Contents

- `crates/fs-build`: the library and the command line `fs-build` (`run --wait`, `result`, `list`, `serve`).
- `crates/fs-build-mcp`: the MCP server `fs-build-mcp` with the tools `build.run`, `build.result`, `build.list` (off unless a human turns it on). The tools and the seat profile `seat.ai.builder` live in `fs-kernel-interfaces` (`fs-mcp`, `serve::build`).

## State

Step B1 of the build-queue cut is on `main` (5da3e4d6, landed 21.12.2026, both advisors' rows). It is not tagged; nothing is released. The runs are stored in a folder behind a trait; the object-host store is a card.

## Open items

The list is `CHECKLIST.md` in the repo.
