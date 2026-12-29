---
type: Decision
title: "Guard: the words that change the AI guard are human-only and device-proven"
description: "The guard module declares the human-only words; a device proof is checked before any write."
status: draft
sources:
  - resource: "FreeSynergy-Net/fs-module-guard, commands.toml and CHECKLIST.md (branches, not landed)"
---

# Guard: the words that change the AI guard are human-only and device-proven

1. The guard module holds the state of the AI guard on the object host: invitations, releases, device keys, calls, consents, the mode and an append-only log. Its kinds offer only `records.read`; nothing is deleted. Ending a record sets `endedAt` once.
2. Eleven words change that state, all `human_only`: invite, uninvite, release, revoke, revoke-program, stop, reopen, decide, enrol, remove-device, recover (recover is not offered yet).
3. Each word needs a signed call: a device key of the person signs the call, the call digest and a one-time challenge; a replayed or other call is refused. The person is the door's stamp, never an argument.
4. A word is one `module_unit` write; the decision reads a snapshot and guards the records it stood on.
5. State: sheet, plans and glue are on branches of fs-module-guard (CI green, rows from advisors); nothing landed yet.

Written by the bundle owner with the help of an AI assistant (Claude).
