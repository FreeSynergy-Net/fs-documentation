---
type: Repo
title: "fs-draw"
description: "Program draw: a data package over the module drawing (vector drawings); the old program is removed from main, nothing new released."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-draw
tags: [draw, program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-draw/blob/5f0a6134/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-draw/blob/5f0a6134/scaffold.toml
generated: {by: "process:okf-round15", at: "2026-12-16T19:56:03Z"}
---

# fs-draw

## What it is

A program to look at and edit vector drawings. It holds no code: it is a description (forms, texts, sample data) over the module [drawing](fs-module-drawing.md). The canvas that shows the shapes exists (fs-kernel-components v0.10.0, drawn by forms 0.11.0 as the block `canvas`); fs-starter 0.10.0 is the first released starter that opens the window. The edit actions are described; no drawing or dragging has been tried yet.

## Contents

`.github/`, `catalog/`, `forms/`, `texts/`, `scaffold.toml`, `CHANGELOG.md`, `CHECKLIST.md`, `README.md`, the licence files.

## Licence

`LICENSE-APACHE` and `LICENSE-MIT` exist at the top level. The README states MIT OR Apache-2.0. GitHub's detector reports Apache-2.0 only.

## State

- On `main` (5f0a6134) the old engine, server, window and starter are removed; their code stays at tag `v0.0.2`. Nothing new is released.
- No generated files and no `windows` check job yet: the capability key `drawing` is missing in the interfaces list.

## Open items

The list is `CHECKLIST.md` in the repo.
