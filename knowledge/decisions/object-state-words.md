---
type: Decision
title: "Standard state words for objects, components and settings"
description: "Seven fixed words: enabled, disabled, locked, hidden, sensitive, secret, read-only; locked is always the word lock, set and lifted by a human only; sensitive and secret are two levels."
status: draft
x-decided: 2026-12-25
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-documentation/blob/main/knowledge/decisions/ai-access-on-object.md
---

# Standard state words for objects, components and settings

Decided by the user: every object, component and setting uses these seven words and no others for its state.

1. **enabled**: the normal working state. The word "normal" is not used for it.
2. **disabled**: switched off. Always shown with a reason.
3. **locked**: nobody changes the value, the one who set the lock included. The lock shows its reason, who set it and when. It is a standard object attribute.
4. **hidden**: not shown in lists and views; the value is unchanged.
5. **sensitive**: personal data. Shown only to the owner and to allowed people, masked by default, never handed to an AI.
6. **secret**: never shown to anyone; kept in the vault.
7. **read-only**: fixed by the description of the kind; no one changes it through the program, and no lock is needed.

## Rules

- **Lock, never protect.** The word is always "lock" (locked, lock, unlock). "Protect" and "protected" are not used for this meaning.
- **Human-only lock.** Setting a lock and lifting it is a right of a human only. No program, workflow or AI sets or lifts a lock.
- **Sensitive is not secret.** They are two levels. Sensitive data is shown to its owner and allowed people (masked by default) and is never given to an AI. A secret is shown to nobody and lives only in the vault (see [ai_access](ai-access-on-object.md): secret fields are never visible to an AI).
- **Disabled needs a reason**; locked needs reason, who and when. A state without them is incomplete.
- **Locked versus read-only.** Read-only comes from the kind and holds for every object of it; a lock is set on one object or value and can be lifted.

## Clash with the components contract (ruled)

In fs-components-commands, `State::is_locked()` meant "disabled or unsupported", a different meaning from "locked" above. Ruling: `State::is_locked` becomes `State::is_disabled`; an unsupported command counts as disabled, and it carries a reason. A follow-up card folds the `Unsupported` variant into `Disabled`. `Mode::Locked` keeps its name. After the change the word "locked" has one meaning in the interfaces.

Written on 25.12.2026 from the user's decision; written with the help of an AI assistant (Claude).
