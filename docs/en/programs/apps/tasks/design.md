# Tasks — design

**Status (2026-11-06): items and `subscribe` are built; boards and views are proposals.** Back to the [overall plan](../roadmap.md) · [requirements](requirements.md).

## Idea

A person wants to know what to do next. A board, a list and a timeline are ways of seeing that, so they are views of one
program, not programs themselves. This replaces the earlier plan for `fs-kanban` and `fs-timeline`.

- **One program, personal or for a group.** A task's owner is a person or a group, and can change. Nothing is decided up front.
- **One task, several contexts.** The same task can appear on a project board, on my personal list and in the calendar.
- **A task stands on its own (decided, ADR 0050).** `fs-tasks` owns JSCalendar `Task`. `fs-calendars` owns `Event` and shows
  tasks only through the interface of `fs-tasks`. `fs-calendars` no longer has a `Task` model of its own.

`fs-projectmanagement` is a suite on top: tasks, history, resources, surveys, whiteboard, wiki.

## Data

| Piece | Standard | Notes |
|-------|----------|-------|
| Task | JSCalendar 2.0 `Task` | [Projects standards](../../../data/projects/standards.md) |
| Dependencies | RFC 9253 | "blocks" and "duplicates" are a gap |
| Extended status | RFC 10051 | |
| Board, column (`List`), swimlane, limit | ❌ none | **Own specification** (candidate no. 3); first model in [projects technical](../../../data/projects/technical.md) |
| Moving a card | `Update` on `task_link`, not on the task | Moving a card on my board must not change the task for everyone |
| Link to a decision | Gap | Lets a task say why it exists; connects to `fs-forms` |

## Open-source gaps worth closing

From the [research](https://github.com/FreeSynergy/fs-documentation/blob/main/research/projectmanagement-landscape.md):
a decision as an object linked to tasks, one task in several scopes, and the personal and group use of the same data.
Capacity and baselines belong to [`fs-resources`](../resources/index.md).

## Patterns

| Pattern | Use |
|---------|-----|
| Repository | `TaskRepository`, `BoardRepository` over `Store` |
| Command | Moves and edits, with `apply` and `invert` for undo (ADR 0042) |
| Strategy | Mapping from column to status; ordering |
| Observer | Live updates to frontends and presence |
| Facade | `Tasks` as the single entry point of the core |

## Interface sketch

| Interface | Capabilities |
|-----------|--------------|
| `Tasks` (root) | `capabilities()`, hands out the others |
| `Items` | `task.create`, `task.edit`, `task.assign`, `relation.create`, `label.assign` |
| `Boards` (placeholder) | `board.open`, `board.create`, `column.create`, `column.limit`, `card.move` |
| `subscribe` | Live changes |

Attachments go through `fs-files`, people through `fs-contacts`, groups through `fs-groups`.

## Views

Workbench `kanban-board` and a compact "my next tasks", `task-list`, and `timeline-gantt`, each usable inside other
programs. See [planned components](../../../components/planned.md).

## Working together (state 0.0.8, unreleased)

- **Assign and unassign:** `fs-tasks assign <id> <actor-iri>` / `unassign`, and the form field "Assigned to" in the
  window. A person is stored as a reference (the actor IRI plus the shown name), never as a free name (ADR 0085). The
  move to the shared `PersonRef` type waits for `fs-interfaces` (ADR 0085, consequences).
- **Who holds what:** the board and the day list filter by holder and count tasks per person.
- **Whole-day due dates:** stored as `T00:00:00` with `showWithoutTime`, no zone.
- **Texts:** MessageFormat 2, German and English (ADR 0057).
- **Not here:** own columns and boards (wire schema), the card side panel with input fields (`fs-components`),
  comments (comment topic).

## Open questions

1. Are columns statuses? The analysed tools differ: in some, they are; in others, free lists. We propose optional mapping.
2. Time tracking: part of `fs-tasks`, or of `fs-activities`? We propose recording it as history.
