---
type: Decision
title: "What protects a release: tag rows, CI, signing, the additions-only index check"
description: "The release approval click is gone (29.12.2026). A release is protected by two advisor rows on the tag, green CI at the tagged commit, signing, an additions-only check of the crate index, and a post-release row."
status: draft
sources:
  - resource: "strategy record 29.12.2026 (user decision; tag rules of the advisors)"
---

# What protects a release: tag rows, CI, signing, the additions-only index check

1. **No approval click.** On 29.12.2026 the user removed the click gate of the release workflow: no repo has a required reviewer on its `release-signing` environment. A tag run signs and publishes without waiting for a person.
2. **Two TAG rows.** Before a tag is set, two advisors write a row for exactly that commit. Each row names what the advisor read for each tag rule. Only then the owner tags.
3. **The tag rules.** The crate has its line in the crate sources of the Repository (`data/crate-sources.toml`). The package owner check and the semver check are green at the tagged commit. The registry holds no entry yet for that crate and version. The tagged commit has no CI patch, no git or path dependency (except the workspace's own path dependencies), a lock taken from the registry index and the pinned release caller. The version in `Cargo.toml` is the tag, and the changelog has its heading.
4. **CI and signing.** The release workflow runs the checks at the tagged commit and signs what it builds; a crate enters the registry only after its release workflow attested it.
5. **Additions-only index check.** After the release run is green, the tool owner records the expected new entries (the expected-additions list) before the next nightly check. The nightly check must show exactly those new rows and nothing else; a changed or removed entry is red. No consumer pins the new version before that.
6. **Post-release row.** An advisor reads the finished release and writes a row.
7. **Still true:** no session approves a release gate; no secret lives in a repo; a crate that is not on its list is refused whole.

Written by the bundle owner with the help of an AI assistant (Claude).
