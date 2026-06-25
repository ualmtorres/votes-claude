---
description: Validate one implemented story against its acceptance criteria.
argument-hint: STORY_ID (US-XXX | BUG-XXX | TASK-XXX | SPIKE-XXX)
---

# Validate story: $ARGUMENTS

Validate a single implemented story. Keep validation and implementation
separate: **do not fix issues inline** — record them.

## Preconditions

1. `$ARGUMENTS` must be a valid story ID present in `docs/backlog.md`.
2. `docs/stories/$ARGUMENTS/implementation.md` must exist.
   - If not, stop and ask the user to run `/implement-story $ARGUMENTS` first.

## Read

- `docs/stories/$ARGUMENTS/analysis.md` — extract acceptance criteria.
- `docs/stories/$ARGUMENTS/implementation.md` — what was built.
- `docs/testing.md` — test strategy and commands.

## Validate (three dimensions)

1. **Technical validation** — run or propose:
   - tests: `[TEST_COMMAND]`
   - build: `[BUILD_COMMAND]`
   - linters / type checks as defined in `docs/testing.md`.
   If you cannot run a command, propose the exact command for the user to run.

2. **Functional validation** — verify each acceptance criterion by calling the
   relevant endpoint, observing UI behavior, or inspecting files/data/state.

3. **Documentation validation** — confirm affected docs are updated.

Also check for **regressions** in previously working stories.

## Produce

Write **`docs/stories/$ARGUMENTS/validation.md`** based on
`docs/templates/validation-template.md` (Spanish), including the per-criterion
table (PASS / FAIL / PARTIAL), regressions, and a verdict:

- **DONE** — all criteria pass; ready for retrospective.
- **BLOCKED** — list failing criteria with enough detail to open a fix task.

## Update

- `docs/stories/$ARGUMENTS/status.md` → Phase: Validation; State: Done if all
  pass, otherwise Blocked.
- `docs/task-tracking.md` → reflect the result.

## Outcome

State clearly whether `$ARGUMENTS` is **ready for retrospective**.
If BLOCKED, recommend creating a `BUG-XXX` or follow-up item — do not fix here.
