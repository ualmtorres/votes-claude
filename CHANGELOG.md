# Changelog

All notable changes to **claude-project-migration-kit** are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [0.2.0] — 2026-06-22

Repurposed the kit: from bootstrapping a project **from scratch** to
**onboarding an existing codebase** onto the `CLAUDE.md` workflow.

### Changed

- `docs/project-brief.md` → `docs/migration-brief.md`: describes the
  existing app and the motivation/goals for adopting the workflow, instead of
  a hypothetical new project.
- `init-project` → `onboard-project`: now performs direct discovery of the
  existing codebase (stack, architecture, tests, deployment, schema, APIs)
  and only interviews the user for what code cannot reveal. Generated docs
  are as-built, with inferred-vs-confirmed facts marked explicitly.
- `create-backlog`: in addition to deriving features from the roadmap, now
  turns onboarding gaps (missing tests, undocumented business rules, tech
  debt) into backlog items (`TASK-XXX`, `BUG-XXX`, `SPIKE-XXX`).
- `README.md` and `CLAUDE.md`: reframed around adopting the workflow on an
  existing project rather than starting one.

## [0.1.0] — 2026-06-14

Initial release of the starter kit.

### Added

- `CLAUDE.md` — generic operating protocol for Claude Code.
- `README.md` — usage guide (Spanish).
- `VERSION` and this `CHANGELOG.md`.
- Documentation system under `docs/`:
  - inputs: `project-brief.md`, `project-context.md`;
  - knowledge base: `architecture.md`, `business-rules.md`,
    `database-schema.md`, `api.md`, `decisions.md`;
  - planning: `roadmap.md`, `backlog.md`, `task-tracking.md`;
  - quality & ops: `testing.md`, `deployment.md`;
  - memory: `lessons-learned.md`, `project-log.md`,
    `session-summaries/`, `stories/`;
  - reusable `templates/` for story artifacts and session summaries;
  - `future-skills-migration.md` describing the path from commands to skills.
- Command set under `.claude/commands/`:
  `init-project`, `create-backlog`, `refine-backlog`, `analyze-story`,
  `review-design`, `implement-story`, `validate-story`, `retrospective`,
  `run-story`.
- Technology-agnostic `.gitignore` covering OS, editor, Python, Node, build,
  cache, environment and secret files.

### Notes

- This is the **first** starter kit version. It is intentionally
  technology-agnostic: stacks are expressed as placeholders
  (e.g. `[BACKEND_STACK]`, `[DATABASE]`, `[TEST_COMMAND]`).
- The workflow is implemented with **commands** in `.claude/commands/`. Some
  Claude Code environments surface these commands in the same invocation
  interface as skills; this is expected. See `docs/future-skills-migration.md`.
- Any previous project-specific material is preserved under
  `starter-previous-docs/` as reference only.
