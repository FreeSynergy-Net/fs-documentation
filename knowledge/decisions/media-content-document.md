---
type: Decision
title: "Media content: Document is the base; Image, Audio, Video are kinds; content() replaces blob()"
description: "One base kind Document holds one content reference (FileRef); Image, Audio, Video and later kinds extend it; the object host's blob() becomes content()."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/main/CHANGELOG.md
---

# Media content: Document is the base; Image, Audio, Video are kinds; content() replaces blob()

- The base is the ActivityStreams 2 `Document`, an object-layer kind (in the released types it extends `CreativeWork`, see the page on the base kinds). It is not a store.
- A `Document` holds one part, `content` (a `FileRef`), plus the facts measured at store time: size and the media type sniffed from the bytes, never the claimed one.
- The object host's `blob()` is renamed `content()` before it is built (today `blob()` is only an unsupported stub of the object host). It returns the `FileRef` and opens the bytes with the caller's door stamp.
- Kinds extend `Document` and add only their difference: `Image`, `Audio`, `Video` first; `Texture`, `Model` and `Archive` when their programs need them.
- Several objects may point to the same content. Content is never copied into an object.
- Variants a person keeps live inside the one object as several references with their axis. Thumbnails and waveforms are a rebuildable cache.
- Content of a type no kind declares is a plain `Document` (a Null Object): stored, listed and downloadable, never opened or run.
- A kind is chosen by data: the `claims` field of its sheet. No `match` and no second kind mechanism.
- Order: one `MediaType` first; then the `Document` sheet and `content()`; then `Image` and `Audio`. Until `content()` exists there is no flat-bytes API.

Source: internal working papers (not public).

Written by the bundle owner with the help of an AI assistant (Claude).
