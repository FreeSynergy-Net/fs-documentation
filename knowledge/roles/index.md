# Roles

- [Strategy](strategy.md) - The contact session: talks to the user, decides what needs a higher level, distributes work and does no mechanics.
- [Controller](controller.md) - A Sonnet session that owns a lane or pipeline: builds, cuts and distributes work packages, starts helpers and reports upward.
- [Advisor](advisor.md) - An Opus session for hard decisions (architecture, cuts, contracts, reviews, verdict lines); every advisor question goes to two advisors, who answer independently.
- [Worker](worker.md) - An agent that does one ordered package in its own worktree and writes a report; it never ticks the checklist itself.
- [Reviewer](reviewer.md) - An agent that reads a commit and gives a verdict line for exactly that commit; it says no to new breaks of the design rules.
- [Helper](helper.md) - A Haiku agent for tasks without a decision: read, search, fetch, write docs, push by a fixed checklist; short reports with evidence lines.
