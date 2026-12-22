---
type: Decision
title: "Public reach and the tool landing route (merge-ff, full run CR-2)"
description: "A release lands only through one chain of tool steps, and a public reach needs a runner proof for exactly that commit; a session verdict never passes the public floor."
status: draft
sources:
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/CHANGELOG.md
  - resource: https://github.com/FreeSynergy-Net/fs-tool-release/blob/main/CHECKLIST.md
---

# Public reach and the tool landing route (merge-ff, full run CR-2)

- Push, `merge-ff` and tag run only with `--reach public` and a passing runner proof for exactly that commit. They never use force, and a tag is never moved.
- A session verdict (a file that says "yes" at a commit) is `session-unproven`. It can serve shared reach, never public reach. Its reach floor is fixed in code; the public allow list stays empty.
- The landing chain is data: head fast-forward check, identity, version, approval, all-green on the branch, `merge-ff`, all-green on main at the same commit, tag, then the remote proof.
- CR-2 (unreleased in the tool's CHANGELOG): a repo can list workflows whose full run must be a real success at exactly the head. The `full-run` step finds that run, waits for it, or starts it on the branch when the branch is at the head. `merge-ff` halts `full-run-missing` without it and never starts a run itself.
- A skipped job is never green, and a push run never counts as the full run.
- The owner allow list is the FreeSynergy-Net organisation only.

Sources: `fs-tool-release` CHANGELOG (Unreleased) and CHECKLIST at origin; `ideas/SCHNITT-wf-werkzeuge-landen-signing.md` and `ideas/CUT-session-verdict.md` (internal cuts, not linked).

Written by the bundle owner with the help of an AI assistant (Claude).
