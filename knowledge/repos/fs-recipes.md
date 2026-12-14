---
type: Repo
title: "fs-recipes"
description: "Recipes program: recipes with ingredient lines and servings scaling; test program over the recipe module, description only."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-recipes
tags: [program, recipe, test-program]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-recipes/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-recipes/blob/main/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:11:03Z"}
---

# fs-recipes

## What it is

A recipe program, like a cooking site: recipes with ingredient lines, a servings scaler and units. It is a test program for units, objects and ingredients. Per the README it has no code of its own (only Forms, a manifest, texts, icon names and sample data); the logic lives in modules, here the recipe module [fs-module-recipe](fs-module-recipe.md).

## Contents

- `CHECKLIST.md`
- `README.md`

## Licence

Not stated: the README names no licence, there is no LICENSE file on origin, and GitHub's `licenseInfo` is null. The checklist lists "licence files like the sibling repos" as open.

## State

- Version: not stated (no `Cargo.toml` or `scaffold.toml` on origin).
- Default branch: `main`.
- Last push: 2026-12-14 (GitHub `pushedAt`: 2026-12-14T19:34:35Z).
- Status per README: nothing is built yet.

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] TP-4: program description (Forms): list, recipe page, scale servings, ingredient lines; sample data (10 recipes) - waits for TP-3 (fs-module-recipe)
- [ ] licence files like the sibling repos
