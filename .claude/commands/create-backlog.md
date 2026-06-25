---
description: Generate an initial story-based backlog from project docs.
---

# Create backlog

Generate the initial backlog in `docs/backlog.md` from existing project
documentation. **Do not write application code.**

## Read

- `docs/migration-brief.md`
- `docs/project-context.md`
- `docs/architecture.md`, `docs/business-rules.md`, `docs/roadmap.md` (as available)
- `docs/testing.md`, `docs/deployment.md` (for gaps detected during onboarding)
- Any guided-interview or discovery findings provided in the conversation.

If key inputs are missing, ask the user to run `/onboard-project` first or to
provide the missing information.

## Process

1. **Identify features.** Derive the main features from goals and scope; align
   them with `docs/roadmap.md` (`F-XX`).
2. **Identify gaps from onboarding.** Review the discovery findings and the
   "marked as inferred / pending confirmation" notes left by
   `/onboard-project` in `architecture.md`, `business-rules.md`,
   `testing.md` and `deployment.md`. Turn relevant gaps into items:
   - missing or insufficient test coverage → `TASK-XXX`;
   - undocumented or unconfirmed business rules → `TASK-XXX` (confirm and
     document) or `SPIKE-XXX` (if the behavior itself is unclear);
   - known defects surfaced during discovery → `BUG-XXX`;
   - significant tech debt blocking future work → `TASK-XXX`.
3. **Group stories by feature** (use `Feature: —` for onboarding-gap items
   that don't map to a roadmap feature).
4. **Create items** with appropriate types:
   - `US-XXX` — user-facing functionality;
   - `TASK-XXX` — technical/enabling work;
   - `BUG-XXX` — known defects;
   - `SPIKE-XXX` — research where requirements are unclear.
5. **Fill each item** using `docs/templates/story-template.md`:
   priority (P0–P3), story points, feature, dependencies, risk, status.
6. **Write acceptance criteria** for every item.
7. **Do not invent requirements.** Where information is missing, create the item
   but mark it and its uncertain fields as **Pending clarification**.

## Produce

- Update `docs/backlog.md`:
  - keep the conventions section;
  - fill the summary table;
  - add one block per item, ordered by feature then priority.

## Close

Summarize: number of items by type, features covered, and a list of every
**Pending clarification** item the user should resolve. Suggest running
`/refine-backlog` next.
