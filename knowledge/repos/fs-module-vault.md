---
type: Repo
title: "fs-module-vault"
description: "The module vault: a store for secrets (passwords, API keys, tokens) as a service; stage 1 is a personal vault, values go only to doors the person agreed to, every action is written to an audit log first; workspace and tag 0.0.2."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-vault
tags: [module, vault, secrets]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-vault/blob/f703393/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-vault/blob/f703393/CHANGELOG.md
generated: {by: "process:c8-okf-module-pages", at: "2026-12-24T14:10:00Z"}
verified:
  - {by: "process:c8-okf-measured-at-origin", at: "2026-12-24T14:30:00Z"}
---

# fs-module-vault

## What it is

A store for secrets as a service. Stage 1 is a personal vault: one process per person and device; a value is handed out only to a door the person agreed to for that entry (a form field or a runner module given by the host, never a program file); every action is written to an audit log first. It keeps values away from programs that do not ask and from AI helpers that run as another user; consent and management ask the vault password through the service's own prompt. The README says plainly what it is and is not; the threats are in `THREATS.md` and the design in `DESIGN.md`.

## Crates (workspace 0.0.2 at origin/main f703393)

- `fs-vault`: the core (entry state, policy, the repository over an encrypted object-store file, the root key source).
- `fs-vault-envelope`: the one envelope of a vault value (age v1 around a bound header: entry id and version).
- `fs-vault-keyring`: the registry of unsealers (passphrase by default, the operating system keyring as the convenient choice).
- `fs-vault-pinentry`: the ask that the vault service itself starts (a pinentry program).
- `fs-vault-service`: the module as a service (checks the peer program file by the trusted path, refuses early, never grants).
- `fs-vault-store-key`: the client side of a store key (a module leases the key of its own encrypted store from the vault).
- `fs-module-vault-read`: the read side of the module contract: what the vault declares, and nothing it holds.

## State

- The newest tag is `v0.0.2`. The module is young: see the CHANGELOG for what is released.

## Open items

The list is `CHECKLIST.md` in the repo; the threats are in `THREATS.md`.
