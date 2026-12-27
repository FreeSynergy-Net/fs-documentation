---
type: Decision
title: "Sheet-only modules: the shared host starts them from a signed catalog entry"
description: "A sheet-only module has no code; the starter starts one object host per installed sheet, only when the signed catalog entry grants the module name, with reserved names and duplicate claims refused."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-object-host/blob/main/CHANGELOG.md
---

# Sheet-only modules: the shared host starts them from a signed catalog entry

- The module name is a property of the sheet: its `module` field, a checked name. The installer only installs the sheet's files.
- The starter starts one `fs-object-host --module <name>` per sheet found in the trusted system catalog place. A sheet outside that place, or one the user can write, starts nothing.
- The signed catalog entry grants the module names (manifest words `module` and `served-by = "fs-object-host"`). The sheet's `module` must equal that grant.
- Refused, each with a visible reason: a name mismatch; two sheets claiming the same module (neither starts, there is no first-wins); a reserved name (vault, account, person and every native module; the list is data).
- The sheet's `host` line states the host version it needs (for example `>= 0.2`). The package's `Requires` line is generated from it, never typed twice. The host refuses a sheet that needs a newer host.
- State (27.12.2026, checked at origin/main): decided, not built: the starter rule for `module` and `served-by`, the object host's start of sheet-only modules and the generated `Requires` line are open cards in their repos; `fs-object-host --module <name>` itself exists.
- Restart with back-off; a sheet that is gone (uninstall) stops its host.

Source: internal working papers (not public).

Written by the bundle owner with the help of an AI assistant (Claude).
