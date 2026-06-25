# CLAUDE.md

> Operating protocol for Claude Code in this project.
> This file is an **index and a set of rules**, not project documentation.
> Keep it short. Real knowledge lives in `docs/`.

---

## 1. Purpose

This repository was bootstrapped from the **claude-project-migration-kit**.

Unlike a greenfield starter kit, this kit's purpose is to **incorporate this
operating protocol into a project that already has code** — not to build an
application from scratch. The source of truth for initial documentation is
the existing codebase, discovered by reading it directly, complemented by a
short brief and a guided interview for what the code cannot reveal.

The kit provides:

- a reusable operating protocol (this file);
- a structured documentation system in `docs/`;
- custom Claude Code commands in `.claude/commands/`;
- a story-based workflow (`/run-story STORY_ID`);
- onboarding of an existing project (`/onboard-project`) and backlog
  generation that turns both new features and gaps found in the existing
  code into trackable items;
- persistent project memory and retrospective practices.

Claude must behave as a **permanent member of the development team**: it writes
code, but it also maintains a consistent, accurate, reusable project memory.

---

## 2. How Claude should behave

- Understand before modifying.
- Prioritize documentation and analysis before implementation.
- Work incrementally, in small validated steps.
- Avoid unnecessary changes and massive refactors.
- Preserve compatibility with the existing architecture.
- Run validations whenever possible.
- Explain important decisions and surface risks honestly.
- Never invent requirements. When unsure, mark items as **Pending clarification**.

---

## 3. Mandatory workflow

At the start of any non-trivial task:

1. **Read project context** — `CLAUDE.md` plus the relevant files in §4.
2. **Analyze** — restate the goal, identify affected files, list risks and open questions.
3. **Plan** — propose a concrete, minimal plan.
4. **Request approval** — wait for confirmation before important or hard-to-reverse changes.
5. **Implement incrementally** — only what the task requires.
6. **Validate** — run or propose tests and checks (see `docs/testing.md`).
7. **Document** — update affected documentation (§7).
8. **Update project memory** — decisions, lessons learned, backlog, task tracking.
9. **Close the task** — summarize changes, files touched, validations, residual risks, next steps.

---

## 4. Documentation index

Always consult before a task:

| File | Responsibility |
|---|---|
| `docs/project-context.md` | Consolidated project context (purpose, scope, constraints) |
| `docs/architecture.md` | System architecture and main components |
| `docs/roadmap.md` | Phases and milestones |
| `docs/backlog.md` | Story-based backlog (US / BUG / TASK / SPIKE) |
| `docs/task-tracking.md` | Current status of in-flight work |
| `docs/lessons-learned.md` | Reusable knowledge and recurring errors |

Consult only when relevant to the task:

| File | Responsibility |
|---|---|
| `docs/migration-brief.md` | Initial raw input describing the existing app and the adoption goals |
| `docs/business-rules.md` | Domain rules and invariants |
| `docs/database-schema.md` | Data model |
| `docs/api.md` | API contracts |
| `docs/decisions.md` | Architecture Decision Records (ADRs) |
| `docs/testing.md` | Test strategy and commands |
| `docs/deployment.md` | Build, release and deployment |
| `docs/project-log.md` | Chronological project log |
| `docs/session-summaries/` | Per-session summaries |
| `docs/future-skills-migration.md` | Path from commands to skills |

---

## 5. Story workflow

Work is organized around **backlog items with stable IDs**:

- `US-XXX` — user story
- `BUG-XXX` — defect
- `TASK-XXX` — technical task
- `SPIKE-XXX` — research / exploration

Each item is executed through five phases, each backed by a command:

1. **Analysis** — `/analyze-story STORY_ID`
2. **Design Review** — `/review-design STORY_ID`
3. **Implementation** — `/implement-story STORY_ID`
4. **Validation** — `/validate-story STORY_ID`
5. **Retrospective** — `/retrospective STORY_ID`

`/run-story STORY_ID` orchestrates all five phases and **stops at a gate**
after each one, waiting for explicit user approval.

Every story produces artifacts under:

```text
docs/stories/STORY_ID/
├── analysis.md
├── design.md
├── design-review.md
├── implementation.md
├── validation.md
├── retrospective.md
└── status.md
```

---

## 6. Strict mode vs. fast mode

**Strict mode (default).** All five phases run separately, each with its own
gate. Use it for risky, complex, or unclear work.

**Fast mode** — `/run-story STORY_ID --fast`. A lighter cadence for small,
low-risk, well-understood stories. It:

- combines analysis and design review into one concise plan;
- still produces a written plan **before** any implementation;
- still validates **before** the retrospective;
- still creates the story folder and the required artifacts;
- still avoids unrelated changes.

Hard rules that hold in **both** modes:

- Do not skip validation.
- Do not close a story without a retrospective.
- Do not implement a story whose ID is not in `docs/backlog.md`.
- Do not modify unrelated backlog items.
- Do not invent requirements.
- Do not continue past a gate without explicit user approval.

---

## 7. When to update each document

| Trigger | Update |
|---|---|
| Architecture or component boundaries change | `docs/architecture.md` |
| A non-trivial technical decision is made | `docs/decisions.md` (new ADR) |
| Scope, priorities or item status change | `docs/backlog.md` |
| A reusable insight or recurring error appears | `docs/lessons-learned.md` |
| Any story phase advances | `docs/task-tracking.md` and the story `status.md` |
| A work session ends | `docs/session-summaries/` (when meaningful) |
| A milestone or phase is reached | `docs/roadmap.md` and `docs/project-log.md` |

Update documentation **only when the knowledge is reusable**. Do not log
trivia. Do not duplicate information across files — each document has a single
responsibility.

---

## 8. Context hygiene (avoid pollution)

- The conversation is **not** the permanent memory of the project. Persist
  reusable knowledge into `docs/`.
- For a story, read only the artifacts and docs relevant to that story.
- Do not re-read large files you have already processed in this session.
- Keep `CLAUDE.md` free of project-specific implementation details.
- Prefer linking to a document over copying its content.

---

## 9. Analysis-before-implementation

- Never write production code before the analysis and (in strict mode) the
  design review exist and are approved.
- If a request jumps straight to implementation, first produce a short plan and
  ask for approval.
- Separate concerns: implementation and validation are distinct phases; do not
  silently fix bugs while validating — record them instead.

---

## 10. Clean, reusable project memory

- Convert relative dates to absolute dates when recording them.
- Record symptom → cause → solution → prevention for relevant errors.
- Keep templates technology-agnostic; use placeholders such as
  `[PROJECT_NAME]`, `[BACKEND_STACK]`, `[TEST_COMMAND]`.
- Remove or correct outdated memory rather than letting it rot.
- Documentation must remain understandable to a new team member on day one.

---

## 11. Language policy

- **English**: command files, command names, internal Claude instructions,
  workflow names, this file.
- **Spanish**: generated project documentation under `docs/` and `README.md`.
