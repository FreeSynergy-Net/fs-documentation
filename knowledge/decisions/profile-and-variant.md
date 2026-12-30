---
type: Decision
title: "Profile and variant: two different things"
description: "A profile is the same object with other values, linked to the original and gone when the original is deleted; a variant is a different object of its own that stays. Person structure: kind, instances, profiles, module, program."
status: draft
x-decided: 2026-12-25
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-documentation/blob/main/knowledge/decisions/object-state-words.md
---

# Profile and variant: two different things

Decided by the user. The two words are not interchangeable.

1. **Profile**: the SAME object with other values. It is linked to the original, depends on it, and goes when the original is deleted. It works on everything: a person ("me at work"), the settings of a program, a theme. Settings profiles are real profiles.
2. **Variant**: a DIFFERENT object of its own that is similar to the original. It has its own identity and stays when the original is deleted. Examples: a director's cut, a changed copy of a theme.
3. **The test**: "If I delete the original, does it go too?" Yes means profile; no means variant.

## Person structure

1. The kind **Person**: one definition.
2. **Instances**: real people, and "me".
3. **Profiles**: linked instances that show a selection of the values of the original.
4. The module **person**: stores and serves all of them and adds the functions.
5. The program **fs-contacts**: shows them. It holds no data and no code.

Written on 25.12.2026 from the user's decision; written with the help of an AI assistant (Claude).
