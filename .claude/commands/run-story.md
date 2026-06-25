---
description: Orchestrate the full story workflow with approval gates.
argument-hint: STORY_ID [--fast]
---

# Run story: $ARGUMENTS

Orchestrate the complete workflow for one backlog item. Parse `$ARGUMENTS` as a
story ID, optionally followed by `--fast`.

When reading and executing the subcommand files below, treat every occurrence
of `$ARGUMENTS` in those files as the **story ID** (without the `--fast` flag).

## Preconditions

- The story ID must be `US-XXX`, `BUG-XXX`, `TASK-XXX`, or `SPIKE-XXX`.
- The story ID **must exist** in `docs/backlog.md`. If not, stop — do not invent it.

## Hard rules (both modes)

- Do not skip validation.
- Do not close a story without a retrospective.
- Do not implement a story whose ID is absent from the backlog.
- Do not modify unrelated backlog items.
- Do not invent requirements.
- **Do not continue past a GATE without explicit user approval.**

---

## Default mode — STRICT

Run the five phases in order. After each, update
`docs/stories/<ID>/status.md`, stop at the **GATE**, and wait for approval.

### Phase 1 — Analysis
Read `.claude/commands/analyze-story.md` and execute it for the story ID.
Produce `analysis.md`, `design.md`, `status.md`.
**GATE — wait for explicit approval.**

### Phase 2 — Design Review
Read `.claude/commands/review-design.md` and execute it for the story ID.
Produce `design-review.md`.
**GATE — wait for explicit approval.**

### Phase 3 — Implementation
Read `.claude/commands/implement-story.md` and execute it for the story ID.
Produce `implementation.md`; update `task-tracking.md`.
**GATE — wait for explicit approval.**

### Phase 4 — Validation
Read `.claude/commands/validate-story.md` and execute it for the story ID.
Produce `validation.md`. If BLOCKED, stop and report.
**GATE — wait for explicit approval.**

### Phase 5 — Retrospective
Read `.claude/commands/retrospective.md` and execute it for the story ID.
Produce `retrospective.md`; update project memory; propose a commit message.

---

## Fast mode — `$ARGUMENTS` includes `--fast`

A lighter cadence for small, low-risk, well-understood stories. Still safe.

### Phase A — Plan (Analysis + Design Review combined)
Read `.claude/commands/analyze-story.md` and `.claude/commands/review-design.md`.
Produce a **concise** plan across `analysis.md`, `design.md`, and a short
`design-review.md` (consolidated). Create `status.md`.
**GATE — wait for explicit approval before implementing.**

### Phase B — Implementation
Execute `.claude/commands/implement-story.md` for the story ID.
Produce `implementation.md`.
**GATE — wait for explicit approval.**

### Phase C — Validation
Execute `.claude/commands/validate-story.md` for the story ID.
Produce `validation.md`. Never skip this.
**GATE — wait for explicit approval.**

### Phase D — Retrospective
Execute `.claude/commands/retrospective.md` for the story ID.
Produce `retrospective.md`; update project memory.

In fast mode you still:
- produce a written plan before any implementation;
- create the story folder and all required artifacts;
- validate before the retrospective;
- avoid unrelated changes.

---

## Story artifacts (always)

```text
docs/stories/<ID>/
├── analysis.md
├── design.md
├── design-review.md
├── implementation.md
├── validation.md
├── retrospective.md
└── status.md
```
