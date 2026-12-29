# Maintainer handover

For a person who takes over FreeSynergy without the people and the AI sessions that built it. It says where things are, what runs without us, which secrets exist and who may approve a release. Everything here can be checked in the repositories it names; where a fact could not be checked, the page says so.

## 1. The places

1. GitHub organisation `FreeSynergy-Net` holds every repository. The commit identity of all our commits is `FreeSynergy <support@freesynergy.net>`.
2. `fs-tool-release` holds the shared CI and release workflows, the command `fs-release` and `fs-blueprint`, the checks of the coding rules and the data lists the checks read. Its README and its `docs/` folder are the manual of the machinery (`docs/usage.md`, `docs/signing.md`, `docs/crate-index.md`).
3. `fs-crates` is the registry `freesynergy`: the cargo index of our crates and their packaged files. It is filled by a workflow, never by hand (see 4).
4. `fs-documentation` is this site.
5. Every other repository follows its name: `fs-<name>` is a program (descriptions only, no Rust), `fs-module-*` a module, `fs-connection-*` a connection to an outside service, `fs-kernel-*` and `fs-core-*` the base crates, `fs-format-*` a data format. Every repository carries its own `README.md`, `CHANGELOG.md` and `CHECKLIST.md`; the checklist lists what is still open in that repository and nothing else.

## 2. What runs without us

1. Every repository calls the shared workflows from `fs-tool-release` through small caller files in `.github/workflows/` (`check.yml`, `windows.yml`, and `release.yml` where the repository releases). The callers pin the shared workflows by a full commit hash, so a change of the tool reaches a repository only when its pin is raised (`scripts/pin-refs.sh` in `fs-tool-release` raises it).
2. The check runs on every push to a branch other than `main`: formatting, lints (clippy, pedantic), tests, the coding-rules script and a Windows run. A landing on `main` is a fast-forward of a branch whose check was green at exactly that commit.
3. A nightly workflow (`index-nightly.yml` in `fs-tool-release`) proves the generated crate index against the old one. It only reads.
4. The registry `fs-crates` is filled by its own workflow from the tags of the repositories on its allow list (`docs/crate-index.md` in `fs-tool-release` describes it, including its limits). Nobody runs `cargo publish` against it.
5. None of this needs a running AI session. The sessions only wrote and reviewed the code.

## 3. Secrets and who may approve what

1. There are no secrets per repository for signing. Releases are signed with one OpenPGP key. Its secret key and passphrase exist as the GitHub secrets `GPG_PRIVATE_KEY` and `GPG_PASSPHRASE`. A tag run without the key is refused (job `signing-check`): the run is red and nothing is published. Only releases of `kind: library` (no artefacts) go out unsigned.
2. Where the secrets live: the decision of the owner (8 December 2026) is organisation secrets visible to all repositories. `docs/signing.md` says plainly what that means: an organisation secret is not protected by an approval, a job without an `environment:` in a repository that may use it can read it. The protected target is the GitHub environment `release-signing` with the secrets inside it. The owner decided to revisit this with new keys before V1. Which of the two states is live today must be read from the organisation settings on GitHub; this page does not claim it.
3. The job that signs (`finalize` in `_release-finalize.yml`, the action `sign-files`) runs in the environment `release-signing`. With a required reviewer, the run stops there until the owner approves it. The reviewer is the owner's own account, never an account of an agent, and the environment accepts only tags `v*`. Approving that gate is a human decision, in every case. No tool, script or AI session approves it or may be asked to.
4. The first signing key was revoked on 2026-11-07 (its public part is `revoked-release-key-C40F0FBA.asc` in `fs-tool-release`; do not trust it). The current public key and its fingerprint are in `fs-tool-release` (`release-signing-key.asc`). Compare the fingerprint with the one on the website before trusting a download; every release also carries the exported public key.
5. The key is created and kept by the owner; nothing in the repositories generates one. Create, back up, revoke and replace it as `docs/signing.md` says: ed25519, three years, offline machine, a revocation certificate and two copies of the secret key on offline media, the passphrase in the owner's password manager.
6. If the key leaks: import the revocation certificate and publish it, remove the secrets from GitHub, generate a new key, set the new secrets (`scripts/set-signing-secrets.sh`, read it with `--dry-run` first), and tell the users to compare the new fingerprint.
7. Who may merge into a protected branch, who may create repositories and who may change organisation settings is decided by the owner on GitHub. Pushes by agents go only to branches named `unreviewed/<name>`.

## 4. Publisher identity

1. The registry name is `freesynergy`, its index repository `FreeSynergy-Net/fs-crates`. A consumer sets `CARGO_REGISTRIES_FREESYNERGY_INDEX=https://github.com/FreeSynergy-Net/fs-crates` (the README of `fs-tool-release` shows a working example).
2. Releases are draft GitHub releases that are never published automatically; the owner publishes. Each carries checksums, detached OpenPGP signatures, a software bill of materials where the kind has one, and build provenance.
3. The user id of the release key is `FreeSynergy Release <release@freesynergy.net>`. The contact for the project is `support@freesynergy.net`.
4. Texts that an AI helped to write say so in the repository that carries them. Keep that rule.

## 5. Releasing by hand

1. A release is a tag `vX.Y.Z` on `main` of a repository. The release workflow plans first: tag, Cargo version and the CHANGELOG section of that version must agree, and the check run of the tag must be green.
2. The command `fs-release` (from `fs-tool-release`; `fs-release --help` lists it) walks the steps: `lift` (raise the dependencies, run the checks, write a report), `review-request`, `tag`, `push`, `bump` (start the catalog bump) and `flow` (all of them in one run that halts before each human step and is run again to go on).
3. The signing step waits for the owner (see 3.3). After it, the draft release exists; the owner reads it and publishes it.
4. The crate index follows by itself from the new tag if the repository is on the allow list of `fs-crates`.

## 6. Where decisions and rules are kept

1. Decisions of lasting weight are the pages under `decisions/` of this site and the conventions in the `conventions/` folder of this repository.
2. The coding rules the checks enforce are in `fs-tool-release` (`scripts/check_rust_rules.py`, the data lists in `data/`).
3. The open work of each repository is its `CHECKLIST.md`.

## 7. Not written down yet

1. A full list of which repository releases and which does not, and which are on the allow list of `fs-crates`: read `.fs/release.toml` in a repository and `allowed-sources.txt` in `fs-crates`.
2. Whether the public key and its fingerprint are already on freesynergy.net and in the organisation README: `docs/signing.md` asks for it; the state of the website was not checked for this page.
3. Which secrets are live as organisation secrets and which as environment secrets (see 3.2).
4. The recovery steps if the owner cannot be reached: the project has no second signing holder yet. That is a decision for the owner, not something to improvise.

Prepared with the help of an AI assistant (Claude).
