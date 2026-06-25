---
description: Close one story and update project memory.
argument-hint: STORY_ID (US-XXX | BUG-XXX | TASK-XXX | SPIKE-XXX)
---

# Retrospective: $ARGUMENTS

Close a validated story and update the project's persistent memory.

## Preconditions

1. `$ARGUMENTS` must be a valid story ID present in `docs/backlog.md`.
2. `docs/stories/$ARGUMENTS/validation.md` should exist with a DONE verdict.
   - If validation is missing or BLOCKED, stop and report — do not close.

## Read (all story artifacts)

- `analysis.md`, `design.md`, `design-review.md`, `implementation.md`,
  `validation.md`, `status.md`.

## Produce

1. **`docs/stories/$ARGUMENTS/retrospective.md`** based on
   `docs/templates/retrospective-template.md` (Spanish). Record:
   - what was done;
   - what changed;
   - what was validated;
   - errors found (síntoma → causa → solución);
   - lessons learned;
   - architectural impact;
   - follow-up tasks;
   - a proposed commit message.

2. Optionally, a session summary in `docs/session-summaries/`
   (`YYYY-MM-DD-titulo.md`) using `docs/templates/session-summary-template.md`,
   when the work is meaningful.

## Update (only what is needed)

- `docs/backlog.md` — set `$ARGUMENTS` Status to **Done**; add any follow-up items.
- `docs/roadmap.md` — if a milestone/feature advanced.
- `docs/architecture.md` — if structure changed.
- `docs/decisions.md` — add an ADR if a non-trivial decision was made.
- `docs/lessons-learned.md` — only if the knowledge is reusable.
- `docs/project-log.md` — add a dated entry.
- `docs/task-tracking.md` — remove the story from in-flight work.
- `docs/stories/$ARGUMENTS/status.md` → Phase: Retrospective, State: Done.

## Commit

Propose a commit message (do not commit). Suggested format:

```text
$ARGUMENTS: <imperative summary>
```

**Do not commit unless the user explicitly requests it.**
