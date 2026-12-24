---
type: Repo
title: "fs-module-group"
description: "The module group: the one source of truth for groups of people and who belongs to them (since when, with which role); a group is an ActivityStreams Group, a membership an org:Membership relationship; workspace 0.4.1, no tag yet."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-group
tags: [module, group, membership]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-group/blob/ecf8987/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-group/blob/ecf8987/CHANGELOG.md
generated: {by: "process:c8-okf-module-pages", at: "2026-12-24T14:10:00Z"}
verified:
  - {by: "process:c8-okf-measured-at-origin", at: "2026-12-24T14:30:00Z"}
---

# fs-module-group

## What it is

The one source of truth for groups of people and their members (since when, with which role). `LocalGroups` is the provider of the `groups` contract (the crate `fs-group-directory` of fs-kernel-interfaces) over typed object-store tables `group_group` and `group_membership`. Inside, a group is an ActivityStreams 2 `Group` and a membership a `Relationship` in the form of the W3C `org:Membership`.

## Crates (workspace 0.4.1 at origin/main ecf8987)

- `fs-group`: the module core (`LocalGroups`, the tables).
- `fs-group-service`: the module as a service (one process per person, serving the form source of the module group).

## State

- No tag exists in this repo yet (`git tag` is empty); the workspace version on `main` is 0.4.1.
- Root files: `commands.toml` (the sheet), `catalog/`, `texts/`, `metainfo.xml`.

## Open items

The list is `CHECKLIST.md` in the repo.
