---
type: Decision
title: "vault: typed secrets for a module, and the prompt the service itself runs"
description: "A secret a person types for a module waits in the vault only, bound to the asking door and command, claimed once; the vault service asks for the password through its own pinentry process, which it ends at the deadline."
status: draft
x-decided: 2026-12-22
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-vault/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-vault/blob/main/README.md
---

# vault: typed secrets for a module, and the prompt the service itself runs

Decided by both advisors (security rows) and built by C4 on 21 and 22 December 2026. The pages point to origin; the sources above are the truth.

## A secret typed for a module

- A dialog's Secret field hands the text straight to the vault; only an id travels. The id is a reference, never a value.
- The entry waits in memory only, is bound to the typing door and the command the host stamped, expires after a short time, and is claimed once. A module that receives the id asks the vault to claim it; a claim by another door, another command, a bot or an AI run is refused.
- A typing door may have only a few secrets waiting (a cap held as data with a ceiling in code); over it the vault answers with its own word `too-many-inputs` (additive; released with fs-kernel-interfaces 0.8.1).
- The contract is in fs-kernel-interfaces (`ClaimInput`, `InputTarget`, `PendingInput`); the service half is in fs-module-vault.

## The prompt

- The vault service itself asks for the password, through the pinentry program at a fixed absolute path, over its own pipe. A password typed anywhere else is never accepted.
- The service starts and ends that program itself (a small client of the pinentry protocol, because the foreign crate gives no handle to the child): a prompt that outlives its timeout gets the polite signal, a short courtesy wait (data, at most 2 seconds in code), then is killed with everything it started.
- A consent prompt names the verb, the entry and the door in words of the text objects; a label cannot rewrite the sentence.
- Open cards: a test that an unseal timeout at start leaves the vault locked and asks again; an upstream issue for a child handle in the pinentry crate (our §10 route).

Written with the help of an AI assistant (Claude).
