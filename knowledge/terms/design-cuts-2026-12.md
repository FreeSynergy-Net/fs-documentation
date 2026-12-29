---
type: Term
title: "Design cuts of December 2026"
description: "List of the design cuts written in December 2026 (what each one decides, in one line); the cut files are internal working notes."
status: draft
sources:
  - resource: "CLAUDE-2-design.md#1"
---

# Design cuts of December 2026

A cut is a short design note that fixes the shape of one thing before it is built. The notes are internal; this page lists the titles so that a reader knows what has been decided or proposed.

- table / data – records of a kind the person defines, shown and edited as a table
- whiteboard and drawing – free placement on the board, vector content as its own datatype
- ArtCraft libraries behind our traits – small pieces, one adapter each
- quantities and money on the released Measure – octofhir-ucum (exact UCUM) inside, UCUM and ISO 4217 on the wire, one vocabulary for every module
- weather (program fs-weather, module weather, sources, conditions, preferences, suggestions)
- occasions – holidays, personal celebrations and other secular occasions, free time and bonus periods; holidays, food rules and rest times by region and tradition
- rest breaks (module rest, out of the box in Scaffold, switchable off)
- frontend builder + component swap
- two test programs – fs-recipes (units, objects, ingredients) and fs-marketplace (product-group members, GTIN, price, stock, 2D/3D) – on the new shapes
- fs-movies (a movie catalog like imdb.com, zero code) + the rule "a catalog is import/export in a standard"
- fs-git – git with everybody (local, our own host, GitHub, GitLab, Forgejo, any git), not an island
- workflows as OBJECTS (not YAML files)
- the licence object – what may be done with data that comes in or goes out (SPDX names + ODRL rules + who said so)
- the profile tree – every program its own profile, linked only by a shared template; one meaning of "profile"
- Lane object
- open a form that a MODULE owns, without a program description (card from the starter's first-start step)
- the layout model of fs-forms – one declaration per kind of node (B11, family F2)
- the variant rule – kind, attribute, variant, product-group member – and galleries that show 2D and 3D variants of ONE object
- tasks – the database is the truth; outcomes as a registry; views over one task set; files and git as sync targets
- media programs + broadcast + messages as ONE combination (capture, draw, paint, sound, movies, broadcast, messages)
- CUT V0 (vault): the door is GIVEN, never read – who may use a secret, and the sealed value header
- the module sheet – a kind states its parents and its difference, the rest comes from the base; the admin frontend shows it
- run stage 2 of the name wave (crate names) – finish it before the new packages
- shared small values – Revision, PageSize, PageRequest, Clock and Monotonic once in the types crate (see the term page shared-values)

Written by the bundle owner with the help of an AI assistant (Claude); titles taken from the first line of each cut.
