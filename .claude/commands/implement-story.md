---
description: Implement one approved story (only that story).
argument-hint: STORY_ID (US-XXX | BUG-XXX | TASK-XXX | SPIKE-XXX)
---

# Implement story: $ARGUMENTS

Implement a single, approved backlog item. Implement **only** this story.

## Preconditions

1. `$ARGUMENTS` must be a valid story ID present in `docs/backlog.md`.
2. The following must exist:
   - `docs/stories/$ARGUMENTS/analysis.md`
   - `docs/stories/$ARGUMENTS/design.md`
   - `docs/stories/$ARGUMENTS/design-review.md` (with an Approved / Approved
     with conditions verdict)
   - `docs/stories/$ARGUMENTS/status.md`
   - If analysis or design review is missing, stop and ask the user to run the
     earlier phases first.

## Read

- `analysis.md` — acceptance criteria and definition of Done.
- `design.md` — approved approach and file list.
- `design-review.md` — conditions and recommendations to apply.
- `status.md` — current phase.
- Relevant project docs (`architecture.md`, `business-rules.md`, `api.md`,
  `database-schema.md`, `testing.md`) as needed.

## Implement

- Satisfy all acceptance criteria.
- Follow the approved design; apply every condition from the design review.
- Create only the files this story requires. Do not implement logic that
  belongs to future stories.
- **Do not perform unrelated refactoring.** Touch only what this story needs.
- Add or update tests where appropriate (see `docs/testing.md`).
- Document non-obvious or externally constrained decisions.

## Produce

Write **`docs/stories/$ARGUMENTS/implementation.md`** based on
`docs/templates/implementation-template.md` (Spanish): ficheros creados,
ficheros modificados, cambios realizados, condiciones aplicadas, pruebas,
pasos de verificación manual, riesgos.

## Update

- `docs/stories/$ARGUMENTS/status.md` → Phase: Implementation, State: In Progress.
- `docs/task-tracking.md` → reflect the new phase.

Do **not** mark the story as Done — that happens only after validation passes.

## Gate

> **GATE — Implementation ready for `$ARGUMENTS`.**
> Verify manually using the steps in `implementation.md`.
> Approve to continue to Validation.
