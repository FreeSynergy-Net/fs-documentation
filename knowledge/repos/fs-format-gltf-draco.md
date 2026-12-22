---
type: Repo
title: "fs-format-gltf-draco"
description: "Format package: Draco-compressed glTF (KHR_draco_mesh_compression) to plain glTF model bytes, bounded; core written, trait wrapper waits for interfaces 0.8.1."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-format-gltf-draco
tags: [format, model, gltf, draco]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-format-gltf-draco/blob/52a3966c3dc324f379c28fe6a8bb7d3185ebd3fb/CHECKLIST.md
generated: {by: "process:c8-manual", at: "2026-12-22T00:00:00Z"}
---

# fs-format-gltf-draco

## What it is

A format package: it reads glTF 2.0 models that require the Draco mesh compression and returns plain glTF binary, so the Bevy wrapper (which decodes only plain glTF) can show them. The core is two plain functions: `measure` (what the file requires) and `to_plain_gltf` (decode under `Limits`). The decoder is the foreign pure-Rust `draco-gltf` / `draco-core` (Apache-2.0), used unchanged; one repair pass drops the empty accessors it leaves behind.

## State

- Core and six tests on branch `unreviewed/core-c8-r3` / `-r4` (not landed): a Draco-encoded quad decodes to plain glTF with the same vertices; the user's 3.6 MB test model becomes 10.9 MB; the library builds for `wasm32-unknown-unknown`.
- The repo has no CI yet (card). A security row from both advisors is needed before any release (the decoder reads untrusted bytes).
- The thin `Format` wrapper waits for `Format::convert_content` and `FormatSpec.reads_features` in fs-kernel-interfaces 0.8.1 (decision page below).

## Related

- [Draco models: convert as a stream, selected by required features](../decisions/draco-format-convert-content.md)
- [fs-lib-scene-bevy](fs-lib-scene-bevy.md)
