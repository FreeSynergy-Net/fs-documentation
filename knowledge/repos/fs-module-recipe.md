---
type: Repo
title: "fs-module-recipe"
description: "Module recipe: recipes with ingredient lines and exact scaling of servings; description only so far, first slice planned."
status: draft
resource: https://github.com/FreeSynergy-Net/fs-module-recipe
tags: [recipe, module, datatype]
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-module-recipe/blob/main/README.md
  - resource: https://github.com/FreeSynergy-Net/fs-module-recipe/blob/main/CHECKLIST.md
generated: {by: "process:okf-seed-interim", at: "2026-12-14T21:00:00Z"}
---

# fs-module-recipe

## What it is

Per the README, a recipe is a kind of the ValueFlows Recipe (and a creative work), with ingredient lines that refer to products and with scaling through exact quantities. Other programs reuse it; this module holds the recipe data and its rules. The program that shows it, fs-recipes, is a description only and is planned later. Allergens, vegan and gluten-free are not part of the first version.

## Contents

- `CHECKLIST.md`
- `README.md`

## Licence

Not stated: no LICENSE file on origin; the checklist lists "licence files like the sibling repos" as open.

## State

- Version: not stated (no `Cargo.toml`).
- Default branch: `main`.
- First slice planned, not landed: list, get and open one recipe, ten sample recipes as data, scaling of servings with exact math.

## Open items

From `CHECKLIST.md` on `main`, unchecked lines verbatim:

- [ ] TP-3: kind Recipe + IngredientLine as a kind of ValueFlows Recipe (check the base and name clashes first); scaling through Quantity - waits for TP-2 (resource module) and UN-1 (units)
- [ ] licence files like the sibling repos
