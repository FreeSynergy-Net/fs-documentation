---
type: Repo
title: "fs-kernel-interfaces"
description: "The contracts everything agrees on: Cap'n Proto schemas and the Rust traits, test providers and conformance kits of each topic (messages, files, people, groups, tasks, events, places, texts and more), one crate and one version per contract; the OS contract fs-kernel-os is tagged 0.9.0."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces
tags: [interfaces, contracts, kernel]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/6277811e/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-interfaces/blob/6277811e/CHANGELOG.md
generated: {by: "process:c8-okf-kernel-pages", at: "2026-12-24T13:00:00Z"}
verified:
  - {by: "process:c8-okf-measured-at-origin", at: "2026-12-24T14:30:00Z"}
---

# fs-kernel-interfaces

## What it is

The repository of the contracts. A contract says what any provider of a topic can do; an interface is a target and does not grow: it is published as a draft, tested by at least two independent users, then fixed as 1.0 and after that changes only by a clear jump to a new version. Every provider offers all of a contract. Each contract has its own crate with its own version (since 0.8.6 the repo no longer moves all crates in lockstep).

## Crates (versions at origin/main 6277811e)

- Contracts with traits and kits: `fs-kernel-os` 0.9.0 (the one OS object as a family template: privilege, places, processes, packages, link), `fs-module` 0.9.0 (the module contract and the typed `ModuleCatalog`), `fs-events` 0.9.0, `fs-storage` 0.9.0, `fs-kernel-catalogs` 0.9.0, `fs-kernel-guard` 0.9.0 (the AI brake as values and one decision), `fs-actor-kinds` 0.9.0, `fs-person-directory` 0.9.0, `fs-group-directory` 0.9.0 (fakes, rules and fixed sample data of the groups contract), `fs-kernel-scene-frame` 0.9.0, `fs-kernel-scene-stage` 0.9.0.
- Standards as small crates: `fs-kernel-decision` 0.8.8, `fs-kernel-connection` 0.8.7, `fs-kernel-formats` 0.8.7, `fs-kernel-license` 0.8.7, `fs-kernel-signing` 0.8.7, `fs-kernel-weather-source` 0.8.7, `fs-kernel-risk` 0.8.6, `fs-kernel-registry` 0.8.6 (a leaf, std only), `fs-notification` 0.1.0, `fs-llm` 0.1.0.
- The wire: `fs-interfaces` 0.9.0 (Cap'n Proto schemas, one owner per topic, with committed generated code until its deletion release), `fs-mcp` 0.8.6 (the MCP tool generator that reads the contracts), `regenerate` 0.8.6 (regenerates the committed code with our own compiler), `fs-fixture-kit` 0.8.6 (the shared hooks of every conformance fixture).

## State

- The newest tag is `fs-kernel-os-v0.9.0`; the older lockstep line ended at v0.8.6 (CHANGELOG at the root is frozen there, each crate has its own CHANGELOG since).
- Local heads for the next wave exist (fs-kernel-os 0.10.0 and fs-kernel-module 0.10.0 are not tagged or in the registry yet): they are the kernel wave of the three-wave plan and are not facts of this page until they land.

## Open items

The list is `CHECKLIST.md` in the repo.
