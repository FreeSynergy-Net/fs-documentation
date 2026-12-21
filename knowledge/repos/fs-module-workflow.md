---
type: Repo
title: "fs-module-workflow"
description: "Workflow module: workflows and their steps as objects, read from Serverless Workflow files (read-only slice)."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-workflow
tags: [workflow, module]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-workflow/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-workflow/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-workflow/blob/main/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:58:35Z"}
---

# fs-module-workflow

## What it is

The FreeSynergy workflow module: workflows and their steps as objects (kinds `workflows` and `steps`), read from Serverless Workflow files. It is a read-only slice: the service reads the flow files at start and shows them as a list, one workflow, and its steps in columns for person, AI, machine and other. Nothing is created, changed, run or triggered.

## Contents

- `.cargo/`
- `.config/`
- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `CHECKLIST.md`
- `Cargo.lock`
- `Cargo.toml`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `catalog/`
- `clippy.toml`
- `commands.toml`
- `crates/` (`fs-workflow`, `fs-workflow-import-swf`, `fs-workflow-service`)
- `metainfo.xml`
- `texts/`

## Licence

MIT OR Apache-2.0, per `README.md` and `Cargo.toml` (`[workspace.package] license`). `LICENSE-APACHE` and `LICENSE-MIT` exist at the top level; there is no plain `LICENSE` file. The GitHub licence metadata reports Apache-2.0 only.

## State

- Version: 0.0.1 (`Cargo.toml`, `[workspace.package]`).
- Default branch: `main`. Last push: 2026-12-14T17:25:47Z (GitHub `pushedAt`).
- Dev-only `[patch.freesynergy]` block pins fs-kernel-interfaces and fs-kernel-rpc to git revisions (not tags) until 0.7.0 is tagged (`Cargo.toml`, `CHECKLIST.md`).
- The flow files are not shipped by the module package yet (`README.md`, `CHECKLIST.md`).
- Status 21.12.2026 (origin `main`, head ebd6e344): `main` holds the workflow runner: the interpreter for `call`, `do` and `switch`, four `object.*` data workflows (create, update, delete, restore; files in `workflows/`), `StoreImporter`, and the port `WriterRole` (install identity). Version 0.0.4 is not released; the last tag is `v0.0.3`. Source: `CHANGELOG.md` section Unreleased.

## Open items

- [ ] `run.input` is OFF-SPEC in OUR files: swf-core is right (SW DSL 1.0 puts the input inside `run.workflow.input`; our files write `input` beside `workflow`, about 55 tasks). Fix our files through `workflow-maintenance`; do NOT post an upstream issue. The importer names each drop in `left_out` (counting them per file for the proof is optional).
- [ ] 4 off-spec files (`address-change`, `style-new`: `do` inside `for`; `coordinator-round`, `docs-cleanup`: `run.script` as a bare string) and the `run.input` spelling: fix through `workflow-maintenance` before the WO-8 switch, or they stay foreign (importer reports them as `off-spec` / `not-in-model`).
- [ ] Importer: nested tasks (`do` in `do`, `for.do`, `fork.branches`, `try`, `switch` targets) are kept inside their top-level step's raw part, not as own steps (unique ids per list); decide with the edit slice whether they become steps. Kit rows 2-3 (export, byte-equal) need `Format::write` (WO-5/edit slice).
- [ ] WO-5: read all 73 flows + `run/rules.yaml` + `chains/*.chain.yaml` through the importer; report and foreign list to the [role]; round trip equal.
- [ ] WO-6: contract read half: `workflows.capnp` read (the keys `workflow.list/get` in `capabilities.txt` have their own line above); packaging lines (Repository `data/rpm-repos.txt`, Catalog `packages.toml`, `workflow.sources` in `catalog/settings.toml`); `release-environment-check` before the first tag.
- [ ] Capability keys (additive change of fs-kernel-interfaces `crates/fs-interfaces/data/capabilities.txt`, additive, after the 0.7.0 tag): the module declares the real read commands `workflow.list` and `workflow.get` (14.12.2026), but the keys are NOT on the list (checked on `next/0.7.0` head 7d8a5ca), so the installed `fs-starter 0.0.25` REFUSES the module: `red module-refused module="workflow" why="command-set-unreadable: command-capability-unknown"` (a module whose only commands are unknown is refused). Needed lines: `workflow | Workflows | planned | ...` (the topic, as `people`), `workflow.list | List workflows | stable | Listing the workflows` and `workflow.get | Read a workflow | stable | Reading one workflow by its name`. With the same commands under known keys the starter accepts it (`ok module-up`, `ok read form=rows`, `ok read form=cards-in-columns`): The install works only after these keys are released.
- [ ] `workflow.search` (text search of the list): the door's `list` word takes only `limit`, the search text is the word `search` over the leaf `workflow.name` (`SEARCH_LEAF`, already a filter of the list form): declare `workflow.search` and set `ReadForms::search` when the keys exist.
- [ ] Before any tag: fs-kernel-interfaces and fs-kernel-rpc 0.7.0 are tagged; drop the dev-only `[patch.freesynergy]` block (git `rev` pins of the `next/0.7.0` heads, so CI resolves them) and pin the tags.
- [ ] `Column::label` hands out the word of the column as a raw `&'static str`: make it a text-object name when the shared text set exists (with the `step.column.*` card below).
- [ ] Gap: the actor "machine" has no released actor-kind key in `fs-actor-kinds` (only `person()`/`ai()`); until it has one `StepActor::Machine` is matched in one place (`step_actor.rs`). Card for fs-actor-kinds (`core.service`?).
- [ ] Reserved: `body` of `Workflow` is empty and never read (OX-2 not designed).
- [ ] Install: the module package does not ship the flow files; `workflow.sources` default `/usr/share/freesynergy/workflows` is empty after `dnf install` (the list is empty and the service says so). Decide with the [role]: a generated noarch data package from fs-tool-release CI (review question 2). The setting itself (`workflow.sources` in `catalog/settings.toml`) waits for the settings module reading at start (settings of a module are owned by a program today).
- [ ] Owner: replace the stand-in id (`StandInOwner`, `data/standin-owner.txt`) by the installation source of the person module as soon as it serves on 0.7. The stand-in is ONE constant id on every installation: it must never reach a write or store slice.
- [ ] Maker: no `maker()` / `data/catalog.rs` yet (no program links the module in; the RPM does not need it). Add with the first linked program (as person).
- [ ] Import words `create` and `step.add` (the `made` words of the importer) are import words only; they become declared commands with the edit slice (WO-9); the read slice declares only `workflow.list` and `workflow.get`.
- [ ] Cards show the nested tasks as the raw text of their top-level step (description after the summary); decide with the edit slice whether they become cards.
- [ ] Texts: the shared names `common.*` do not exist yet in any repo; the words `step.column.*` are own until the shared set exists (define once, refer everywhere).
- [ ] The service reads the files once at start; a re-read (reload command or a watch) comes with the store (D5).
