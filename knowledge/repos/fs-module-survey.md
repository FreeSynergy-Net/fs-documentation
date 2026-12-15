---
type: Repo
title: "fs-module-survey"
description: "Module survey: ask and collect, a survey as typed tables with eight question kinds, three ways in and a ballot box; on main with a development patch, no tag; the tag-prep branch is not landed."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-survey
tags: [survey, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-survey/blob/0c6ff607/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-survey/blob/0c6ff607/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-survey/blob/0c6ff607/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-survey/blob/42e45aa1/CHANGELOG.md
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-module-survey

## What it is

The module `survey`: ask and collect. A survey is a list of questions; the ActivityStreams 2 `Question` is the standard it follows. It holds the survey in typed tables, eight kinds of question as objects, five answer conditions (also joined by all / any / one / not), the design commands, three ways in (named, anonymous-open, anonymous-once), a ballot box over `fs-ballot` that releases anonymous answers once at the close, invitations and the rights rules. Counting procedures, decisions, windows and group logic do NOT belong here. The windows that ask come from [fs-kernel-forms](fs-kernel-forms.md).

## Contents

At the head of `main`: `.cargo/`, `.github/`, `catalog/`, `crates/` (`fs-module-survey`), `texts/`, `CHANGELOG.md`, `CHECKLIST.md`, `README.md`, `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `LICENSE-APACHE`, `.fs-rules.toml`.

## Licence

Apache-2.0 (`Cargo.toml`, README); `LICENSE-APACHE` at the top level, no `LICENSE-MIT`.

## State

- No tag; the CHANGELOG heading says "0.0.1 (not released)" on `main`. `main` is 0c6ff607 (last push 2026-12-15T18:36:32Z); its `Cargo.toml` still carries a development `[patch]` for `fs-person` (a git revision) and `rust-version` is 1.95.
- The branch `unreviewed/tag-prep` (head 42e45aa1, "Tag prep 0.0.1: drop the unused dev patch for fs-person (registry pins only), changelog heading with the working-version note, V1 review card") is NOT landed (not an ancestor of `main`); on it the `[patch]` block is gone.
- Honest limit (README and checklist): without a person module that brings `Marking` (who is an AI) and `Delivery` (tokens to people), every answer counts as an AI and no token is issued.

## Open items

`CHECKLIST.md` on `main` (0c6ff607) holds 10 unchecked lines (not copied), among them: the forms for a survey designer and for answering, the person ports `Marking` and `Delivery`, the `survey.*` keys commit in the interfaces repo (the module is served from a dev branch until then), a CI line for pull requests, and a card for publishing a survey as a platform poll.
