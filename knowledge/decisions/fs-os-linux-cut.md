---
type: Decision
title: "fs-os-linux is cut to what the peer crates do not have"
description: "fs-os-linux keeps only the package kinds, repo sources, the process query, the privilege and the tool list; the rest is deleted after the peer head."
status: draft
sources:
  - resource: "internal move list of 29.12.2026 (not public)"
---

# fs-os-linux is cut to what the peer crates do not have

1. Decision (29.12.2026): replace, never wrap, no re-export.
2. Kept: the package kinds `rpm` and `deb` (modules of `packages`), `repo_sources`, `process_query` (the Linux answer of `ProcessesPart::running`), the one real privilege elevation with its identity, and the closed tool list as data (one list in the peer later).
3. Deleted: the Unix link way, places, family picker, session and identity, process start and stop; the peer crate and `fs-core-os` already implement them. The old modules go after the peer head has its rows.
4. The old repos `fs-os-rpm`, `fs-os-deb` and `fs-os-targz` are to be retired (a user step); the rpm kind lives in `fs-os-linux`.
5. State: the cut is on a branch, not landed; the Windows side is paused.

Written by the bundle owner with the help of an AI assistant (Claude).
