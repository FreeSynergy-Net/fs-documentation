---
type: Decision
title: "Format characters: one list in fs-core-characters"
description: "The Unicode format characters (category Cf) and the bidirectional controls are listed once, in the lowest crate; person text refuses only the bidirectional controls, a standard name every format character."
status: draft
sources:
  - resource: "FreeSynergy-Net/fs-core-registry, crates/fs-core-characters (main 69df15aa)"
---

# Format characters: one list in fs-core-characters

1. The crate `fs-core-characters` (layer 0, no dependency) holds the ONE list of the Unicode format characters (general category `Cf`, Unicode 16: 21 ranges, 170 code points): `FORMAT_RANGES` and `is_format_character`. It also names the subset `is_bidi_control` (the embeddings and overrides U+202A to U+202E, the isolates U+2066 to U+2069).
2. No other crate keeps a list of its own. `fs-core-code` escapes every `Cf` character and U+2028/U+2029 in a log by this list; before, its copy missed three ranges.
3. Person text (`Line`, `Prose` of `fs-core-value`) refuses control characters, U+2028/U+2029 and the bidirectional controls only. The joiners U+200C and U+200D, emoji and flag sequences, U+200B, the soft hyphen, the Arabic number signs and the marks U+200E/U+200F stay writable, because people write them.
4. A `StandardName` refuses every `Cf` character: a name is compared and shown in many places, so it stays plain.
5. U+2028 and U+2029 are not `Cf`; the function `is_format_character` gives false for them, and a caller that refuses them asks for them itself.
6. State: landed on main of `fs-core-registry`; not tagged yet. At the workspace tag, `fs-core-characters` is published before `fs-core-code` and `fs-core-value`.

Written by the bundle owner with the help of an AI assistant (Claude).
