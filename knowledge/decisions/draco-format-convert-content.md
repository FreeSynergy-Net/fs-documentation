---
type: Decision
title: "Draco models: convert as a stream, selected by required features"
description: "One additive Format method convert_content (default NotOffered) and FormatSpec.reads_features; the plain glTF output is stored behind a file reference, never inside a Reading."
status: draft
x-decided: 2026-12-22
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-format-gltf-draco
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/main/crates/fs-interfaces/src/object/format.rs
---

# Draco models: convert as a stream, selected by required features

Decided jointly by both advisors on 22.12.2026 (asked by C8).

- The existing `Format` trait stays; ONE additive method `convert_content(src, out, limits)` with a default of `NotOffered` streams the bytes of a file in and the canonical form of its kind out (for a model: Draco glTF in, plain glTF out). A guard `convert_checked` refuses a package whose declaration does not list every feature the file requires.
- The output is never a blob inside a `Reading`: the host stores it behind a file reference; the plain variant records that it was derived from the original upload.
- A package declares the features it reads as data (`FormatSpec.reads_features`; for glTF the `extensionsRequired` names). The catalog picks the package by media type and measured features; no match means the file is refused, never shown wrong.
- Limits are profile data with code floors (vertices, indices, decoded bytes, texture bytes, time, output to input ratio at most 32 by default).
- The Model kind (extends Document) does not exist yet; the existing `Model` value of fs-types (glTF only) is filled meanwhile.

State: built on a local branch of fs-kernel-interfaces; C6 carries it in 0.8.1 after the advisors' rows. Not yet checked against a release.
