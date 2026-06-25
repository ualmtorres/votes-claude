---
description: Onboard an existing codebase onto this project's workflow.
---

# Onboard project

Incorporate the `CLAUDE.md` workflow into a project that **already has
code**. Unlike a greenfield kit, the source of truth is not a hypothetical
brief — it is the existing repository. **Do not write or refactor application
code in this command.**

## Read

1. `CLAUDE.md` — the operating protocol.
2. `docs/migration-brief.md` — the initial input (may be partially filled).

## Step 1 — Discover the existing codebase

Before asking the user anything, inspect the repository directly:

- Directory/module structure and apparent architectural style.
- Dependency manifests (e.g. `package.json`, `go.mod`, `pyproject.toml`,
  `pom.xml`, `*.csproj`, `Gemfile`) to identify the real stack and versions.
- Entry points (`main`, server bootstrap, routes/controllers).
- Existing tests and how they're run (test framework, CI config).
- Build/deploy artifacts (`Dockerfile`, CI/CD pipelines, IaC, manifests).
- Existing docs, READMEs, comments that already describe behavior or intent.
- Database access code, migrations, or schema files, if present.
- API definitions (routes, OpenAPI/Swagger, GraphQL schemas, proto files).

Treat everything found here as **confirmed fact**, not as something to ask
the user about again.

## Step 2 — Guided interview (only for what code cannot reveal)

Ask focused questions, in batches, **only** about what the codebase cannot
answer:

- business intent and domain rules behind the code;
- known pain points, tech debt, and risks;
- goals for adopting this workflow;
- non-goals (what must NOT change);
- priorities — which areas to document and work on first;
- team context and tacit knowledge.

Do not invent answers. For anything that stays unresolved, record it as
**Pending clarification** rather than guessing.

## Generate or update (Spanish)

Fill these documents from their existing templates, combining discovery
findings with interview answers. For anything inferred from code rather than
confirmed by a person, mark it explicitly (e.g. "inferido del código,
pendiente de confirmar").

- `docs/project-context.md` — purpose, scope, constraints (mostly from the
  interview).
- `docs/architecture.md` — **as-built**: real components, real stack, real
  data/control flows found in the repository.
- `docs/business-rules.md` — rules and invariants found in code (validations,
  guards, conditionals) plus what the interview adds; mark undocumented
  behavior that needs confirmation.
- `docs/database-schema.md` — schema as found in migrations/models/DDL.
- `docs/api.md` — endpoints/contracts as found in routes or schema files.
- `docs/roadmap.md`
- `docs/backlog.md` (seed structure only; full generation is
  `/create-backlog`)
- `docs/testing.md` — the **actual** test commands, frameworks and coverage
  found, not placeholders, where discoverable.
- `docs/deployment.md` — the **actual** build/deploy process found.
- `docs/task-tracking.md`
- `docs/project-log.md` (add an "Incorporación del proyecto existente"
  entry, dated)

## Rules

- Do not implement, fix, or refactor code.
- Prefer facts confirmed by reading the code over assumptions. Use
  placeholders such as `[BACKEND_STACK]`, `[DATABASE]`, `[TEST_COMMAND]` only
  for what genuinely cannot be determined.
- Do not duplicate content across documents.
- Flag gaps you find (missing tests, undocumented business rules,
  unmaintained areas) — `/create-backlog` will turn relevant gaps into
  backlog items.

## Close

End with:

1. A summary of which documents were created or updated.
2. A short **discovery summary**: stack detected, test/deploy setup found,
   and the most relevant gaps (undocumented logic, missing tests, deuda
   técnica).
3. The list of open questions / **Pending clarification** items.
4. A request for the user to **review the generated documentation**, and a
   suggestion to run `/create-backlog` next.
