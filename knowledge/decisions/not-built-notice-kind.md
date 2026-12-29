---
type: Decision
title: "NoticeKind: one closed notice kind for what is not built yet"
description: "Anything used before it is built raises a non-stopping notice with a feature key and writes a log row."
status: draft
sources:
  - resource: "internal cut of 29.12.2026 (not public)"
---

# NoticeKind: one closed notice kind for what is not built yet

1. User order (29.12.2026): no text rule. Whatever is not built yet, when used, raises a NON-STOPPING notice and writes a log row; the log becomes one high-priority card per feature.
2. `NoticeKind` is ONE closed core type next to the host's refusal codes; an unknown wire word is refused. Members: the existing page notice words, `not-built`, and `not-installed` (a released provider exists in the catalog but is not installed here: offers the installer, makes no card).
3. A `not-built` notice always carries a feature key (feature kind, name); the feature kinds are a closed set: word, form, scope, kind, block, setting, format.
4. The text is the shared text object `notice.not-built` with the arguments kind and name; the frontend renders it in the person's language.
5. State: shape accepted by advisors; the core type is built by the object host owner, the wire change by the connection owner. Nothing landed yet.

Written by the bundle owner with the help of an AI assistant (Claude).
