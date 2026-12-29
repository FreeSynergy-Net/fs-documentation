---
type: Decision
title: "Crate registry: the sparse index in the Repository"
description: "The registry freesynergy is a sparse index in the folder crates/ of the Repository repo; the old fs-crates index is frozen."
status: draft
sources:
  - resource: "FreeSynergy-Net/Repository, docs/en/crates-registry.md"
---

# Crate registry: the sparse index in the Repository

1. The registry `freesynergy` is a sparse registry in the folder `crates/` of the Repository repo (branch `main`). Index string: `sparse+https://raw.githubusercontent.com/FreeSynergy-Net/Repository/main/crates/`. Crate files lie at `crates/crates/<name>/<name>-<version>.crate`. Reading needs no login.
2. A crate is in it only after its release workflow attested it (checked against `data/crate-sources.toml` and `data/accepted-signers.toml`), or when it is an imported old crate listed with its checksum in `data/crate-import.toml`.
3. Checked on 29.12.2026: a throw-away project resolved and built `fs-core-value 0.4.0` from it.
4. The old index `https://github.com/FreeSynergy-Net/fs-crates` is frozen and never gets the new crates. Every repo moves its `.cargo/config.toml` to the new index string.
5. A release owner gives every crate a line in `data/crate-sources.toml` BEFORE the tag; a release that bundles a crate without a line is refused whole.

Written by the bundle owner with the help of an AI assistant (Claude).
