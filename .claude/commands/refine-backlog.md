---
description: Improve an existing backlog before implementation (conservative).
---

# Refine backlog

Improve the existing backlog in `docs/backlog.md` so it is ready for
implementation. Make **conservative** changes only — do not invent scope.

## Read

- `docs/backlog.md`
- `docs/project-context.md`, `docs/roadmap.md`, `docs/architecture.md` (for context)

## Analyze each item

Detect and report:

1. **Vague stories** — unclear goal, role, or benefit.
2. **Missing acceptance criteria** — none, or untestable.
3. **Missing dependencies** — implied prerequisites not declared.
4. **Oversized stories** — too large for one iteration; candidates to split.
5. **Blockers** — items that cannot proceed (mark Status: Blocked with reason).

## Improve (conservatively)

- Clarify wording without changing intent.
- Add or sharpen acceptance criteria that are clearly implied.
- Declare obvious dependencies.
- **Suggest** splits for oversized stories; only split when the division is
  unambiguous, preserving IDs and creating new sequential IDs for the parts.
- Do not change priorities or scope without flagging it.
- Where intent is unclear, mark **Pending clarification** instead of guessing.

## Produce

1. Update `docs/backlog.md` only after the conservative improvements above.
2. Append a short report to `docs/task-tracking.md` under
   "Informes de refinamiento":
   - stories reviewed;
   - problems detected;
   - changes applied;
   - splits proposed;
   - items left as **Pending clarification**.

## Close

Summarize the report and list the decisions that still need the user's input.
