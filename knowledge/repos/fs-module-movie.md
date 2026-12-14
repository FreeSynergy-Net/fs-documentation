---
type: Repo
title: "fs-module-movie"
description: "Module movie: Movie and Credit kinds with person references; first read-only slice, working version, lightly tested."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-movie
tags: [movie, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-movie/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-movie/blob/main/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-movie/blob/main/Cargo.toml
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:11:03Z"}
---

# fs-module-movie

## What it is

The movie module: a movie is a kind of the base kind CreativeWork, and a credit (who did what in a movie) points to a person profile by reference, never to a record of its own. Programs reuse this module, which holds the movie data and its rules. The README describes a first read-only slice (kinds Movie and Credit, roles as data, a port with a memory store, sample movies and the service `fs-movie-service`) as a working version that is only lightly tested and may change.

## Contents

- `.cargo/`
- `.config/`
- `.fs-rules.toml`
- `.gitattributes`
- `.github/`
- `.gitignore`
- `CHANGELOG.md`
- `CHECKLIST.md`
- `Cargo.lock`
- `Cargo.toml`
- `DESIGN.md`
- `LICENSE-APACHE`
- `LICENSE-MIT`
- `README.md`
- `catalog/`
- `clippy.toml`
- `crates/`
- `metainfo.xml`
- `texts/`

## Licence

MIT OR Apache-2.0, per `Cargo.toml` (`[workspace.package] license`). The README states no licence. Both `LICENSE-APACHE` and `LICENSE-MIT` exist at the top level and there is no plain `LICENSE` file; GitHub's `licenseInfo` reports Apache-2.0 only.

## State

- Version: 0.0.1 (`[workspace.package]` in `Cargo.toml`); the workspace has two crates, `fs-movie-module` and `fs-movie-service`.
- Default branch: `main`.
- Last push: 2026-12-14 (GitHub `pushedAt`: 2026-12-14T19:53:51Z).

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] `movie.create`, `movie.edit` and `movie.delete`, and the commands to add and remove a credit (with the expected revision, as in fs-module-document).
- [ ] Store over fs-objects (crate `fs-movie-store`, a second implementation of the port `Movies`, run by the conformance kit); the service runs on the memory store seeded with the samples until then.
- [ ] Credits resolved to display names: the module person gives the name of a profile; today `director`, `actor` and `author` values are references.
- [ ] Group and organisation credits (studio, production company) with their own roles (producer, composer, cinematographer ...): new entries of `data/roles.toml`, no code.
- [ ] The release year as a full `datePublished` date where the day is known; the year stays the default.
- [ ] Reader's language chain from the connection instead of the fixed `en` for titles and synopses; German synopses for the samples.
- [ ] Posters and trailers as media objects (waits for the media variants of fs-kernel-types); import of foreign movie data keeps its source licence.
- [ ] Remove the DEV PATCH block of Cargo.toml and take registry versions once fs-kernel-types 0.1.12 (the base kinds) and the 0.7.0 line are tagged.
- [ ] First CI run on the branch head (fmt, clippy, tests, the windows job).
