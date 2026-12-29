---
type: Repo
title: "fs-module-packages"
description: "Module packages: the gates, installed packages and install jobs."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-packages
tags: [module, packages]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-packages/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-packages/blob/main/CHECKLIST.md
generated: {by: "claude-sonnet-5-5 (repo page writer), read from origin", at: "2026-12-21T12:00:00Z"}
---

# fs-module-packages

## What it is

Crate `fs-package` holds the gates (`Gates::judge` answers Admitted or every reason; five fixed gates) and the download/check/confirm steps; crate `fs-package-service` serves rows `package` and `job` and the person-only commands `package.install/update/uninstall`, `job.cancel`. The system is an `OsObject` (rpm first). Each job records where its offer came from and why.

## State

- main 4b798879 (21.12.2026), tag v0.3.0. Known refusals: no read link as its own service, rpm `package.running` not answered yet.
- Licence: MIT OR Apache-2.0.

## Open items

See `CHECKLIST.md` of the repo (read from origin, never copied here).
