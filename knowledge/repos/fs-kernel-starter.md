---
type: Repo
title: "fs-kernel-starter"
description: "FreeSynergy starter: the host that starts a program from its blueprint package without compiling it."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-kernel-starter
tags: [starter, kernel, host]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-starter/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-starter/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-starter/blob/main/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-starter/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-kernel-starter/blob/main/RELEASE-NOTES.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T17:58:43Z"}
---

# fs-kernel-starter

## What it is

The FreeSynergy starter: the host that starts a program from its blueprint package (`scaffold.toml`, `forms/` and texts) without compiling it. The host owns the parts that are the same in every program (session, update, appearance, help, the MCP switch, SCIM/OAuth), and the modules are built once and run as services. The library is `crates/fs-starter` and the host binary is `fs-starter` (`crates/fs-starter-host`).

## Contents

- `.cargo/`
- `.config/`
- `.fs-lock-sources.toml`
- `.fs-rules.toml`
- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `CHECKLIST.md`
- `Cargo.lock`
- `Cargo.toml`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `PRIVACY.md`
- `README.md`
- `RELEASE-NOTES.md`
- `clippy.toml`
- `crates/`
- `packaging/`
- `tests/`

## Licence

MIT OR Apache-2.0, per `README.md` and `Cargo.toml` (`license`). `LICENSE-APACHE` and `LICENSE-MIT` exist at the top level; there is no plain `LICENSE` file. The GitHub licence metadata reports Apache-2.0 only.

## State

- Version: 0.0.29 (`Cargo.toml`; top entry of `CHANGELOG.md`).
- Latest tag: `v0.0.29` (verified on origin; the tag list starts with v0.0.29, v0.0.28, v0.0.27).
- Branches `unreviewed/starter-070`, `-r2` to `-r12` and `unreviewed/starter-release-070` (head f186231, version 0.7.0) exist on origin; none is landed and no tag `v0.7.0` exists yet.
- Default branch: `main`. Last push: 2026-12-14T17:37:10Z (GitHub `pushedAt`).
- The 0.0.29 entry in `CHANGELOG.md` says that the window of a module waiting for its owner refreshes by itself, and that module services write a log to `<state>/freesynergy/logs/<module>.log`. The same entry says both are NOT proven in a real run (CI tests only).
- `README.md` status line still says 0.0.11 while `Cargo.toml` says 0.0.29; the README's own checklist item says it describes the target, not the current state.
- No `scaffold.toml` at the repository root (checked on the root listing).

## Known gap

Blinc boundary (starter 0.7.0, per C1; the release branch is not landed): the starter binary links `fs-forms-run` and `fs-components` by git tag (forms v0.9.0, components v0.8.1) with a `[patch.freesynergy]` block, because Blinc is not on crates.io yet; the host crate `fs-starter-host` is registry-only (no component crates). It ends when Blinc is published; the card "Blinc boundary: remove the git-tag links" is to be in this repo's `CHECKLIST.md`. Accepted for the first release (starter 0.7.0, forms 0.9.0); C4's weekly Blinc check watches it. See [Blinc boundary](../rules/blinc-boundary.md).

Origin check, 2026-12-15: the branch `unreviewed/starter-release-070-r2` named by C1 was NOT found on origin. `unreviewed/starter-release-070` (head f186231, "release: 0.7.0 (CHANGELOG, dev patch still in)", not an ancestor of `main`) carries version 0.7.0 and git-revision pins, but no Blinc card in its `CHECKLIST.md`. So the wording above is C1's, not yet verified on origin.

## Open items

- [ ] README describes the target instead of the current state; rewrite it to the real state.
- [ ] Host answers the settings contract itself, so an installed settings module is never asked; hand the contract to the module and drop the host adapter.
- [ ] Setting names show as raw keys; the words exist in starter texts but the rows do not read them.
- [ ] Labels of the framework's settings come from whoever declares them.
- [ ] N1: texts (word ids, en + de as text data) for the refusal codes ref-kind-unknown, ref-module-not-admitted, ref-record-unserved, ref-nothing-allowed, ref-action-not-offered, before IO-2 shows them.
- [ ] N2: the type-to-module mapping lives in the program description `[[type]]` rows AND in the modules' `[[kinds]]`; derive one from the other, or check that they agree.
- [ ] N3: `Refusal` of ReferencedActions should implement the Why trait when it is touched.
- [ ] N4: at the fs-interfaces 0.7.0 pin, add a doc line: the `may` of the form wire is the per-row key list, not RightsRules::may (now `decide`).
- [ ] No tag or publish of a starter that calls ReferencedActions before an end-to-end test against a real door (Package single-record) exists (IO-2).
- [ ] S-1: a settings-backed `Preference` replaces `NoPreference` (shell.rs): the starter reads the frontend choice from `fs.shell.frontend` and the look from `fs.look.*`. Acceptance: installed package, change the setting, the next start uses it, proven by a test.
- [ ] The offer list of `fs.shell.frontend` is empty (an empty frontend list is passed to `catalog_with_look`): fill it from the installed frontends.
- [ ] The starter reads `fs.look.color-scheme`, but settings write `fs.look.scheme`: one key (owner: components, see its checklist); the window host needs `--color-scheme`.
- [ ] Proof per style from the installed package: a test showing that choosing a style changes what the window draws (not only the log line).
- [ ] Name which program reads the settings `fs.shell.week-start`, `fs.shell.refresh-ms` and the icon-set, font, motion and sound look settings; settings nobody reads are removed or wired.
- [ ] First start of the person in a window: the forms host cannot open a form a module owns (`me`, "This is you") without a program description; needs a way in fs-forms-run, then `WindowPending` becomes a real question (card for the forms repo).
- [ ] First start: after `me.create`, the name comes as `person.profile.create describes=me` (optional chain of the profile-name form); not built here.
- [ ] First start: check the real form `me` of fs-module-person 0.6.4 and the in_person stamp of the door against a real service (only fakes are tested).
- [ ] First start: after the confirm, the OPTIONAL display-name step is a described first-act workflow drawn by the people frontend and opened by the starter; no code here.
- [ ] First-start window: acceptance by a real launch loop run (person service + window) in run 5; not verified here.
- [ ] 0.0.28 (review finding): the first-start need `person@=<installed version>` is a tautology: take the accepted range from what the host is built against (as data) and refuse an installed person outside it with a named notice.
- [ ] Process-level test of the first act: a fake `person` module as a separate process (form `me`, 0 rows) proves `first_act` end to end; today the positive test uses a fake door with the real records because a linked build births `me` itself.
- [ ] Remove the duplicate `fs-person-service` (0.5.0 and 0.6.1) from the dev-dependencies.
- [ ] Prove the first-start window in a real launch loop with the installed (process-model) person module: form drawn, repaint, menus and keys, theme swap, Cancel lets the program window follow, closing the launch window ends the run.
- [ ] A module that stays Refused (not-ready, status 503) must say why in the log (catalog in the run-5 proof gave no reason).
- [ ] FS-1: the yes/no words of the first-start step are text objects per locale.
- [ ] FS-2: the release note says that the first-start window path is not proven in a real launch loop until the proof above is done.
- [ ] FS-3: the waiting modules come from `requires` (data), not from a list in code.
- [ ] FS-4: `Reply::of` is visible to its module only.
- [ ] FS-5: a start that fails because of a crash and a start that fails with `owner-no-me` look the same in one log line; tell them apart by the module's own `owner-no-me` exit.
- [ ] N2: refuse `me` as a program name. N3: `Started.module` is a typed name.
- [ ] FW-1: `waiting.start` runs on the UI thread; move it off. FW-2: the person records must be connected before the window opens (state it in the CHANGELOG).
- [ ] Live repaint: `LookFollow` applies off the UI thread and asks for no redraw; prove end to end and in an installed package.
- [ ] S-1b: M1 write through `Surface::writable` and `save_writable` (no `Settings::save`, no allow row); K1 test ThisProgram accepted and bot refused; N1 reap the child; the switch grace time (`READY_GRACE`, 1.5 s) as data (`fs.shell.switch-ready-ms`) and off the UI thread; K2 no switch for `--picture`, `--steps`, `--sample-data` runs; one checked frontend name type beside `FrontendRef`; no program declares an alias yet (fs-calendars `calendar-week` to `calendar`).
- [ ] L5 / SECURITY C-1 (P3): hand the attested seat in link mode: per maker `Composition::with_attested(key, Attested::Module(ProviderName))` (the key the root knows) and for the window link `Attested::Program` only from `Identity::Installed` (`Local`, `Borrowed`, `Nameless` give none); convert the program name once at the edge to `fs_interfaces::module::ProgramName`. Waits for the rpc door (P2).
- [ ] V1 (L5 decision D1): the starter starts each module service under its own operating-system user (systemd `User=` or `DynamicUser`, sysusers.d; a service account on Windows); the installer packages create that user; a kit row proves that a service of one module cannot read another module's data folder. Until then socket mode gives no module seat and `person.facts` is refused there.
