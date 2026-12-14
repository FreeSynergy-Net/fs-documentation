---
type: Playbook
title: "Every data program opens as fs-<name>"
description: "How a data program package gets its own command fs-<name>, which is a link to fs-starter, and what to check after a release."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-release/commit/8cf115a4
  - resource: https://github.com/FreeSynergy-Net/fs-release/blob/8cf115a4/crates/fs-blueprint/src/package_rpm.rs
  - resource: https://github.com/FreeSynergy-Net/fs-release/blob/8cf115a4/crates/fs-blueprint/src/package_msi.rs
x-verified-scope: "the mechanism is read in package_rpm.rs at the commit; which released packages lack the link is reported by the starter owner from package listings and is not re-checked here"
---

# Every data program opens as `fs-<name>`

**What happens.** The package builder (`fs-blueprint`, repo `fs-release`) adds the command `/usr/bin/fs-<name>`, a link to `fs-starter`, to the RPM of every data program (commit `8cf115a4`, 8 Dec 2026). The name comes from the manifest. The package `Requires` `fs-starter` 0.0.14 or newer, the first version that maps the name it was called by to the program, and its `.desktop` entry uses `Exec=fs-<name>`. The program repo holds no code.

**Not covered.**
- Frontend and module packages carry no command by design.
- The Windows installer says "no command `fs-<name>` yet" in `package_msi.rs`.
- No deb builder exists yet; the same link must be added when it does.

**Check after a release.** List the built RPM (`rpm -qlvp <file>`) and look for `/usr/bin/fs-<name>` pointing to `fs-starter`; start the program only as `fs-<name>`, never through starter flags.

**Known gap (reported, not re-checked here).** `fs-tasks` packages up to 0.0.18 lack the link, because its release workflow pins a build tool that predates the commit above. The fix is to move the pin and release the next version.
