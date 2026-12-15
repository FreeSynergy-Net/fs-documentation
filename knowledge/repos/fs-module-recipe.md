---
type: Repo
title: "fs-module-recipe"
description: "Module recipe: recipes with ingredient lines and exact scaling of servings; slice R1 (module and service crates) on main, no tag; the tag-prep branch is not landed."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-recipe
tags: [recipe, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-recipe/blob/0bb8ab7b/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-recipe/blob/0bb8ab7b/CHECKLIST.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-recipe/blob/0bb8ab7b/Cargo.toml
  - resource: https://github.com/FreeSynergy-Net/fs-module-recipe/blob/761224d1/CHANGELOG.md
generated: {by: "process:okf-round9", at: "2026-12-15T19:30:00Z"}
---

# fs-module-recipe

## What it is

A recipe is a kind of the ValueFlows Recipe (and a creative work, schema.org Recipe names), with ingredient lines that refer to products and scaling through exact quantities. Other programs reuse it; this module holds the recipe data and its rules. The program that shows it, [fs-recipes](fs-recipes.md), is a description only.

On `main` (head 0bb8ab7b, "Remove the dead msrv.yml") slice R1 is landed in two crates: `fs-recipe-module` (kind `Recipe`, `IngredientLine` with an exact `Quantity`, exact scaling with one rounding rule as data, port `Recipes` with a memory store and a conformance kit, ten sample recipes as TOML data, source id `recipe.sample`) and `fs-recipe-service` (rows and single-record forms, `recipe.list`, `recipe.get`, `recipe.scale`, catalog, texts en and de). Allergens, vegan and gluten-free are not part of the first version.

## Contents

At the head of `main`: `.cargo/`, `.config/`, `.github/`, `catalog/`, `crates/`, `texts/`, `CHANGELOG.md`, `CHECKLIST.md`, `README.md`, `Cargo.toml`, `Cargo.lock`, `clippy.toml`, `LICENSE-APACHE`, `LICENSE-MIT`.

## Licence

MIT OR Apache-2.0 (`Cargo.toml`); both licence files at the top level.

## State

- No tag; `main` CHANGELOG says "Unreleased". `rust-version` 1.95; no `[patch]` block on `main` (verified on origin, 2026-12-15). Last push: 2026-12-15T18:35:56Z.
- The branch `unreviewed/tag-prep` (head 761224d1, "Tag prep 0.0.1: changelog heading with the working-version note, stale patch card ticked, V1 review card") is NOT landed (not an ancestor of `main`).

## Open items

`CHECKLIST.md` on `main` (0bb8ab7b) holds 18 unchecked lines (not copied), among them: TP-3 (the kind waits for the resource module and units), the `recipe` key and catalog entry in the interfaces repo, the program side of [fs-recipes](fs-recipes.md) (drop its own sample file, point to `recipe.sample`), ingredient lines as their own kind, and `recipe.create` / `recipe.edit`.
