---
type: Decision
title: "Shared object words: clone, link, unlink, archive, unarchive, merge, and the level rule"
description: "Six more words on the base Object (clone, link and unlink, archive and unarchive, merge), each with floors in code, and a standing rule: every new word states its level."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/main/CHANGELOG.md
---

# Shared object words: clone, link, unlink, archive, unarchive, merge, and the level rule

- Every word is reached only through a workflow bound on `Object` (`object.clone.direct`, `object.link.direct`, `object.unlink.direct`). The door decides the rights first.
- `link` and `unlink` add or remove an EXISTING object by its reference. No copy is made. `unlink` never deletes the target; a deleted target shows "not available".
- `clone` is a hard copy (AS2 `Create` with `prov:wasDerivedFrom` = the source). A clone never widens rights or audience: the owner is the asker, and rights are re-derived from the target container. Secret fields are never copied.
- `archive` and `unarchive` set a state, not trash: the object leaves the default lists, is never purged by time, and can be restored.
- `merge` turns two records of one kind into one. The loser becomes a Tombstone with `dcterms:isReplacedBy`. Two records with different owners are never merged; the audience is the narrower of the two.
- Absent by design: `clone` and `merge` on vault entries and accounts; `clone` on a person (a profile may be cloned); `merge` never joins two real persons.
- **Standing level rule:** every new word on `Object` states its level. All = on `Object` for every kind. Family = a function set a group of kinds joins by data (for example `links@1`, `items@1`). Kind = one kind's sheet, extending a shared word where one exists.
- First search the existing words and sets, then decide the level. A new row in the level table needs a level-3 line in the cut.

Sources: `ideas/CUT-object-layer.md` section 15 (internal cut, not linked).

Written by the bundle owner with the help of an AI assistant (Claude).
