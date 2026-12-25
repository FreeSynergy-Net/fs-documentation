---
type: Decision
title: "ai_access: what an AI may see of an object kind"
description: "A kind-level word on the base Object, no, view or allowed; the default is no, kinds may only be stricter, the vault is a floor in code."
status: draft
x-decided: 2026-12-21
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/e313019e/CHECKLIST.md
---

# ai_access: what an AI may see of an object kind

- `ai_access = no | view | allowed` is a word of the kind, on the base Object. Default: `no`.
- A kind may only be stricter than what it extends, never looser.
- The user's switch `fs.mcp.enabled` (`mcp-enabled` is a synonym) opens only what the kind allows; it never widens it.
- The vault is a floor in code. Secret fields are never visible to an AI.
- State words (sensitive, secret, locked and the rest): [object-state-words](object-state-words.md).
- Status: a card, not step 1 of the object layer. The card is on `main` of fs-tool-release (commit e313019e, checked 21.12.2026). The bridge that uses it is [fs-connection-mcp](../repos/fs-connection-mcp.md).

Written by the bundle owner (C6 worker) on 21.12.2026 from the cut and the checklist named in the sources; Written with the help of an AI assistant (Claude).
