# FreeSynergy — software that belongs to you

**Free for everyone, forever. Your data stays yours. Programs that work alone and work together.**

You are tired of apps that want your money, your data or your attention. Of a calendar that does not talk to your tasks. Of messages scattered over five programs. Of a subscription that ends and takes your work with it.

FreeSynergy is built differently, from the ground up. It is a family of programs for everyday work together: contacts, calendar, tasks, files, texts, messages, polls, and more. We are building it in the open, and we are at the beginning. Please read the status column below before you get excited.

## Why

- **Free, with no paywall, ever.** No premium, no ads, not today and not later. Someone with little money gets the same software as a company.
- **Your data stays with you.** You work on your own copy, and it is kept for you. Saving is not exporting: only an export produces a file you hand on. Nothing leaves your machine unless you say so.
- **One engine, many frontends.** A message is a message, whichever program brought it. Under each program sits one engine, and on top of it sit frontends from very simple to complete. You pick one and can switch; your data goes with you.
- **Everything speaks to everything.** Each program runs alone. Together they share the work, through open interfaces.
- **Alone first, together later.** A diary, a list, a project can start with you and become shared. You do not decide up front.
- **People first, AIs welcome but marked.** An AI takes part as a participant, never as a hidden listener. It is marked, and it does not act without your release.
- **Open to the last block.** Where an open standard exists we use it. Where none exists we write one and give it away.

Why we do this is written down in the [manifesto](https://freesynergy.github.io/fs-documentation/manifesto/).

## The programs

Tags are as of 2026-11-17 (checked against GitHub); the status wording is as of 2026-11-08 and has not been re-checked. "Core" means the engine works and is tested, but there is nothing to click yet. "First window" means a provisional window exists. Version numbers start at `0.0.1` and count up in the last place; `0.1.0` is given only when a person can use the program and it passes the owner's hands-on test, `1.0.0` only when two independent users use its interface ([ADR 0064](https://github.com/FreeSynergy-Net/fs-documentation/blob/main/conventions/decisions/0064-versionen-ab-0-0-1.md)).

| Program | Purpose | Repo | Status |
|---------|---------|------|--------|
| People | know who someone is | [fs-contacts](https://github.com/FreeSynergy-Net/fs-contacts) | Core and a first window, `v0.0.14` |
| Calendar | be somewhere at some time | [fs-calendars](https://github.com/FreeSynergy-Net/fs-calendars) | Core and a first window, `v0.0.5` |
| Tasks | know what to do next | [fs-tasks](https://github.com/FreeSynergy-Net/fs-tasks) | Core and a first window (list and status view, no real boards), `v0.0.10` |
| Files | keep and find anything | [fs-files](https://github.com/FreeSynergy-Net/fs-files) | Core and server, no window, `v0.0.11` |
| Maps | know where | [fs-maps](https://github.com/FreeSynergy-Net/fs-maps) | Core (tiles, offline regions, places), no map drawing yet, `v0.0.4` |
| Texts | write and know together | [fs-texts](https://github.com/FreeSynergy-Net/fs-texts) | Core and a first reader window with editing, `v0.0.13` |
| Messages | say something to someone | [fs-messages](https://github.com/FreeSynergy-Net/fs-messages) | Core, AI guard and mail connector, no window, `v0.0.3` |
| Groups | belong together | [fs-groups](https://github.com/FreeSynergy-Net/fs-groups) | Core, no window, `v0.0.2` |
| Activities | remember what I or we did | [fs-activities](https://github.com/FreeSynergy-Net/fs-activities) | Core, no window, `v0.0.2` |
| Resources | know what we have and need | [fs-resources](https://github.com/FreeSynergy-Net/fs-resources) | Core, no window, `v0.0.2` |
| Forms | ask, and decide together | [fs-forms](https://github.com/FreeSynergy-Net/fs-kernel-forms) | Core, no window, `v0.0.2` |
| Draw | think visually | [fs-draw](https://github.com/FreeSynergy-Net/fs-draw) | Core (stage 1), no window, `v0.0.2` |
| Broadcast | show something, and bring it everywhere | [fs-broadcast](https://github.com/FreeSynergy-Net/fs-broadcast) | Stage 1 (forward and record), tested on loopback only, `v0.0.2` |
| Store | install and keep everything up to date | [fs-packages](https://github.com/FreeSynergy-Net/fs-packages) | Core and a first window, pre-release, `v0.0.22` |

Building blocks, which matter because everything above stands on them:

| Block | Purpose | Repo | Status |
|-------|---------|------|--------|
| Objects | one place for what programs keep | [fs-objects](https://github.com/FreeSynergy-Net/fs-kernel-objects) | Working, `v0.0.6` |
| Hub | let the programs find each other | [fs-registry](https://github.com/FreeSynergy-Net/fs-registry) | Working on one device, Linux, `v0.0.2` |
| Identity | know who is allowed in | [fs-identity](https://github.com/FreeSynergy-Net/fs-lib-identity) | Only a Kanidm adapter for groups, no sign-in yet, `v0.0.1` |
| Interfaces | the contracts everything agrees on | [fs-interfaces](https://github.com/FreeSynergy-Net/fs-kernel-interfaces) | All drafts, none 1.0, `v0.0.27` |
| JSCalendar | the same time for everyone | [fs-jscalendar](https://github.com/FreeSynergy-Net/fs-lib-jscalendar) | Library, `v0.0.4` |
| Components | one look, one feel | [fs-components](https://github.com/FreeSynergy-Net/fs-kernel-components) | Working, partly provisional, `v0.0.29` |
| Types | the values every program shares and the type description of their data (layer 0) | [fs-types](https://github.com/FreeSynergy-Net/fs-kernel-types) | Library, `v0.0.1` |
| Rpc | talk between programs (`fs-rpc`); starting programs (`fs-starter`) and the connection to the outside (`fs-connect`) are planned in the same repository (ADR 0097) | [fs-rpc](https://github.com/FreeSynergy-Net/fs-kernel-rpc) | Library, `v0.0.2` |
| Access | SCIM provider and OAuth/OIDC for every program; a repository of its own, below `fs-rpc` ([ADR 0097](https://github.com/FreeSynergy-Net/fs-documentation/blob/main/conventions/decisions/0097-standardgeruest-module-arbeitsweise.md), addendum 17 Nov) | not public yet (planned) | Planned |
| Capnpc | build the contracts with Rust alone | [fs-capnpc](https://github.com/FreeSynergy-Net/fs-tool-capnpc) | Working, `v0.0.1` |
| Release | one way to ship, free of charge | [fs-release](https://github.com/FreeSynergy-Net/fs-tool-release) | In use, `v0.0.10` |

What we do not have yet, plainly: no program has a finished app for ordinary users, there is no sign-in, nothing syncs between devices, and every interface is still a draft. Messages and some data stay on the device they were made on until a key vault exists.

## How to try it

The Store ([FreeSynergy.Packages](https://freesynergy.github.io/fs-documentation/programs/platform/packages/)) is FreeSynergy's own app for installing everything and keeping it up to date. It is a **pre-release**: you install it once by hand from a signed release, and then you install the programs from its catalog ([how to install](https://freesynergy.github.io/fs-documentation/start/install/)). The catalog is still small, and the window is provisional.

You can also try things from source if you are comfortable with a terminal. You need a Rust toolchain on Linux.

- Each core has a small example, for instance `cargo run -p fs-messenger-core --example demo` or `cargo run -p fs-people-core --example demo`.
- People, Calendar, Tasks and Wiki have first windows (`fs-people-app`, `fs-calendar-app`, `fs-tasks-app`, `fs-wiki-app`); the DESIGN file in each repo lists the options and what to try.
- Streaming has `cargo run --example relay`, as described in its README.

Expect rough edges. These windows are provisional and say so.

## How to help

- **Read** the [manifesto](https://freesynergy.github.io/fs-documentation/manifesto/) and the [overall plan](https://freesynergy.github.io/fs-documentation/programs/apps/roadmap/). Tell us where you disagree. That is useful.
- **Try** a program from source and open an issue in its repository when something is unclear or broken.
- **Review.** Every repo has a DESIGN.md with a state table and open points. Fresh eyes find things.
- **Build.** Rust and a pure-Rust GUI (Blinc) are our stack. Pick a program, read its DESIGN.md, and start with what it lists as not built.
- **Say what is missing.** Ideas that are good and new are welcome, and we would rather support them than settle for the old and slow.

All the documentation lives in [fs-documentation](https://github.com/FreeSynergy-Net/fs-documentation), with a reading version at <https://freesynergy.github.io/fs-documentation/>.

## Licence

Our code is MIT OR Apache-2.0.

> We do not only write software. We write a promise that others can take along.

---

## Working on this documentation repository

[![License](https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-blue.svg)](#licence)
[![Deploy to GitHub Pages](https://github.com/FreeSynergy-Net/fs-documentation/actions/workflows/deploy.yml/badge.svg)](https://github.com/FreeSynergy-Net/fs-documentation/actions/workflows/deploy.yml)

This is the official documentation repository for the **FreeSynergy** project.

### 🌐 Live documentation

📖 **View the documentation online**:
👉 [https://freesynergy.github.io/fs-documentation/](https://freesynergy.github.io/fs-documentation/)
### 🌍 Multi-language support

All documentation is maintained in multiple languages to ensure global accessibility:

- 🇬🇧 **English**: [en/](docs/en/) — the only language written by hand
- 🇩🇪 **German / Deutsch**: no longer kept in this repo (`docs/de/` removed on 14.12.2026, PR #2); German becomes generated text data
- 🌍 More languages are added the same way: translated from `en/`

### 📁 Project structure

| Path | Purpose | Published |
|------|---------|-----------|
| `docs/en/` | documentation (source) | yes |
| `conventions/` | rules, decisions (ADRs), templates; the ADRs are published on the site by `scripts/gen_decisions.py` | partly |
| `todo/` | task lists per AI / role | no |
| `temp/` | inbox, drafts, research notes | no |
| `scripts/` | generators, checkers, fixers | no |

### Checks before pushing

`scripts/check-docs.sh` runs the same documentation checks as CI (component standard en/de, component and frontend indexes, and `mkdocs build --strict` after `scripts/gen_decisions.py` when mkdocs is installed; otherwise that step is reported as skipped). Enable it as a pre-push hook once per clone (local setting only):

```
git config core.hooksPath .githooks
```

If an index check fails, run the matching generator without `--check` (`scripts/gen_component_indexes.py --lang <l>`, `scripts/gen_frontend_indexes.py`) and commit the result.

### License

FreeSynergy is free forever and free for everyone. Licensed under either of

- [Apache License, Version 2.0](LICENSE-APACHE)
- [MIT License](LICENSE-MIT)

at your option.
