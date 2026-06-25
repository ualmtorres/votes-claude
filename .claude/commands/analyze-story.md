---
description: Analyze one backlog item before implementation (no code).
argument-hint: STORY_ID (US-XXX | BUG-XXX | TASK-XXX | SPIKE-XXX)
---

# Analyze story: $ARGUMENTS

Analyze a single backlog item before any implementation. **Do not write code.**

## Preconditions

1. `$ARGUMENTS` must be a stable ID: `US-XXX`, `BUG-XXX`, `TASK-XXX`, or `SPIKE-XXX`.
   - If missing or malformed, stop and ask for a valid ID.
2. Verify that `$ARGUMENTS` exists in `docs/backlog.md`.
   - If it does not exist, stop. Do not invent the story.

## Read (context)

- `CLAUDE.md`
- `docs/project-context.md`
- `docs/architecture.md`
- `docs/decisions.md`
- `docs/backlog.md` (the entry for `$ARGUMENTS`)
- `docs/lessons-learned.md`
- `docs/testing.md`

Consult `docs/business-rules.md`, `docs/database-schema.md` or `docs/api.md`
only if relevant to this story. Stay focused on `$ARGUMENTS` — ignore unrelated work.

## Produce

Create the folder `docs/stories/$ARGUMENTS/` if it does not exist, then write:

1. **`docs/stories/$ARGUMENTS/analysis.md`** — based on
   `docs/templates/analysis-template.md`. Cover: objetivo, acceptance criteria,
   contexto relevante, enfoque técnico (resumen), dependencias, riesgos,
   preguntas abiertas, definición de Done.

2. **`docs/stories/$ARGUMENTS/design.md`** — based on
   `docs/templates/design-template.md`. Cover: enfoque, componentes afectados,
   ficheros a crear/modificar, cambios de datos/contratos, trade-offs, impacto
   en arquitectura, plan de pruebas.

3. **`docs/stories/$ARGUMENTS/status.md`** — current phase tracker:

```markdown
# $ARGUMENTS — Status

| Field | Value |
|---|---|
| **Phase** | Analysis |
| **State** | In Progress |
| **Updated** | [YYYY-MM-DD] |

## Phase log
- [YYYY-MM-DD] Analysis started.
```

Documents are written in Spanish (see language policy in `CLAUDE.md`).

## Rules

- Do not implement code or create production files.
- Do not invent requirements; mark uncertainties as **Pending clarification**.
- Do not modify other backlog items.

## Gate

End with an explicit approval gate:

> **GATE — Analysis & design ready for `$ARGUMENTS`.**
> Review `analysis.md` and `design.md`. Approve to continue to Design Review.
