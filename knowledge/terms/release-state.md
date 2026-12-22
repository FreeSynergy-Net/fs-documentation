---
type: Term
title: "State of 22.12.2026: released versions of the shared crates"
description: "Which version of each shared crate is tagged at origin on 22.12.2026, and what 0.8.0 of the interfaces crate will contain; each line points to the origin CHANGELOG."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-rpc/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-object-host/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-objects/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/main/CHANGELOG.md
---

# State of 22.12.2026: released versions of the shared crates

The tag is the release. The facts come only from the CHANGELOG at origin; the link goes to the file itself.

| Repo | Released on 22.12.2026 | Pointer |
|---|---|---|
| fs-kernel-types (crate fs-types) | 0.2.0 (tag v0.2.0) | [CHANGELOG](https://github.com/FreeSynergy-Net/fs-kernel-types/blob/main/CHANGELOG.md) |
| fs-kernel-rpc | 0.12.0 and 0.13.0 (tags v0.12.0, v0.13.0) | [CHANGELOG](https://github.com/FreeSynergy-Net/fs-kernel-rpc/blob/main/CHANGELOG.md) |
| fs-kernel-object-host (crate fs-object-host) | 0.2.0 (tag v0.2.0) | [CHANGELOG](https://github.com/FreeSynergy-Net/fs-kernel-object-host/blob/main/CHANGELOG.md) |
| fs-kernel-objects | 0.5.0 (tag v0.5.0) | [CHANGELOG](https://github.com/FreeSynergy-Net/fs-kernel-objects/blob/main/CHANGELOG.md) |
| fs-kernel-interfaces (crate fs-interfaces) | 0.7.18 (tag v0.7.18) | [CHANGELOG](https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/main/CHANGELOG.md) |

What 0.8.0 of the interfaces crate will contain, as its CHANGELOG section says (no tag yet, so not released):

| Item | Status |
|---|---|
| Typed secret contract: `VaultAction::ClaimInput` and `VaultAccess::claim_input`, a secret a dialog types for a module | not released yet |
| `Context::reconnected`, a person's context copied onto another living connection | not released yet |
| `convert_content` | not in the CHANGELOG at origin: not released yet |

Written by the bundle owner with the help of an AI assistant (Claude).
