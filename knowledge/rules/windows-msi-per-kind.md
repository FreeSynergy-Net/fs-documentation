---
type: Rule
title: "Windows installers: one MSI per kind, machine-wide by default"
description: "Each package kind has its own MSI; install is machine-wide into Program Files with one admin prompt, per-user only as the person's own choice with an honest weaker line and a digest check."
status: draft
sources:
  - resource: "https://github.com/FreeSynergy-Net/fs-documentation/blob/main/conventions/decisions/0051-releases-nur-freie-wege.md"
x-adr: "0051"
x-accepted: "2026-12-15"
---

# Windows installers: one MSI per kind, machine-wide by default

This is the Windows addendum of ADR 0051, accepted on 15.12.2026.

- Each package kind (app, module, data) has its own MSI from one shared template. A module lives under its own folder below the install anchor, an app directly in it, a data package under a programs folder.
- The default install is machine-wide: into `C:\Program Files\FreeSynergy`, with one admin (UAC) prompt per install, chosen by the person.
- A per-user install is only the person's own choice. It is offered with an honest line that it is weaker, and with a digest check.
- The addendum lists what is NOT proven (for example the UAC prompt on a non-admin account, upgrade from one version to the next, SmartScreen before signing); nothing in that list is claimed as proven.

The decision stands only in the ADR (section "Windows MSI per kind", the file has a German name that is only a link target). This page is a pointer and never a copy; if they ever differ, the ADR is right. The machine-wide default is the technical default set on 15.12.2026; the user may overrule it.
