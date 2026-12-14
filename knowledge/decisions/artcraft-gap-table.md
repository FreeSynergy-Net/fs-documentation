---
type: Decision
title: "ArtCraft gap table: what we take through adapters, what we build"
description: "Per area (document, table, drawing, paint, sound, video, pdf, presentation, photo, font) which ArtCraft crates we use through adapters and which gaps we build ourselves, with existing crates checked first."
status: draft
x-decided: 2026-12-14
sources:
  - resource: https://github.com/storytold
  - resource: https://github.com/FreeSynergy-Net/fs-module-table
  - resource: https://github.com/FreeSynergy-Net/fs-module-drawing
  - resource: https://github.com/FreeSynergy-Net/fs-module-document
---

# ArtCraft gap table

Proposal, not a build order. Companion of [Foreign core crates are used through unpublished adapters](artcraft-adapters.md).

## Taken through adapters (unpublished, inside the module repo)
- **Document:** file formats of wordcraft (ODT, DOCX read, DOC read) behind our format kinds; our CommonMark library stays.
- **Table:** gridcraft formula engine and number formats; CSV, ODS and XLSX (read) formats.
- **Drawing and whiteboard:** craft-libs geometry, path booleans and the SVG reader behind our shape traits; not their document model (it clashes with our ActivityStreams objects).
- **Sound:** craft-audio codecs (Opus, FLAC); not the soundcraft application (it builds on a forked audio library).
- **Later, no cut yet:** effects and video (effectcraft, filmcraft), pdf (pdfcraft), presentation (deckcraft), photo (photocraft).

## Gaps we build (existing crates checked first)
- Live collaborative editing: already decided outside this table: Loro for the CRDT and iroh for transport and presence; `yrs` and automerge were candidates and are not used.
- Table charts and pivot: `plotters` for charts, pivot over our own rows.
- Ink smoothing: `perfect_freehand` or small own code on `kurbo`.
- Connector routing: no crate found; layered layout via `rust-sugiyama`.
- DJ board: BPM/key detection none found; time-stretch candidate `signalsmith-stretch` (needs a Windows check); playback `cpal` + `rodio`.
- Waveform and loudness: `ebur128`; peaks our own.
- Video codecs and containers: `rav1e`, `rav1d`, demuxers; H.264 and muxing open.
- PDF writing beyond pdfcraft: `lopdf`, `hayro`, `krilla`; PDF/A open.
- Presentation mode and transitions: none, we build.
- RAW and colour management: `moxcms`; RAW decode: the known candidate (rawler, LGPL-2.1) is not used for now; a licence-clean decoder is still being searched.
- Fonts: `skrifa`, `read-fonts`, `fontdb`, `harfrust`.
- Print layout: none ready-made; spell-check `spellbook`.
- Menus: items of the reference programs are used only as information; the commands we lack become cards.

## Limits
Facts come from crates.io and GitHub metadata; Windows builds are not run (README and CI mentions only). All read ArtCraft repositories declare `MIT OR Apache-2.0`; their notice files ship with our packages. Written by the bundle owner with the help of an AI assistant (Claude).
