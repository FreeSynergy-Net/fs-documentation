---
type: Repo
title: "fs-lib-scene-bevy"
description: "The one crate that names the Bevy engine: Bevy behind the scene contracts; shows glTF models from bytes; first release 0.1.0 landed 22.12.2026."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-lib-scene-bevy
tags: [3d, bevy, scene, wrapper]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-lib-scene-bevy/blob/cb56042893170cb262d0ead5a37a912261cfa0ce/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-lib-scene-bevy/blob/cb56042893170cb262d0ead5a37a912261cfa0ce/CHECKLIST.md
generated: {by: "process:c8-manual", at: "2026-12-22T00:00:00Z"}
---

# fs-lib-scene-bevy

## What it is

The wrapper that is the only FreeSynergy crate to name Bevy (pinned `=0.20.1`, no fork). `BevyEngine` is the engine side of the contract `scene-frame` (pictures out, cpu-shared transport) and the `Stage` of `scene-stage` (node kinds `scene.group`, `scene.marker`, `scene.camera`, `scene.light`, and since 0.1.0 `scene.model`). Bevy never draws a window or a GUI here; the host draws the picture.

## State

- Landed on main at `cb56042` (22.12.2026, rows of both advisors, CI green on Linux and Windows). Pins are registry-only: scene contracts 0.7.18, `fs-scene-transport-shm` 0.2.1. Version 0.1.0 in CHANGELOG; tag and registry line follow.
- `scene.model` shows a glTF binary handed through the port `Models` (`BevyEngine::with_models`); Bevy decodes from an in-memory source. A model is framed from its decoded room; cameras are exposed for indoors.
- Working version, only lightly tested: bundled mode only (decoder inside the program), no limits yet on vertices or texture sizes, `uri` references inside a model not checked. Split mode and its security review come before V1 (cards in CHECKLIST.md).
- Windows CI uses the WARP software adapter; the picture tests pass there with long waits.

## Related

- [fs-format-gltf-draco](fs-format-gltf-draco.md): turns Draco-compressed glTF into the plain glTF this crate shows.
- Path to a visible window: `ideas/NOTE-bevy-viewer-path.md` (scene block in the host, forms runner, viewer component).
