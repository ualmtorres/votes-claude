---
description: Review a story's proposed design before implementation.
argument-hint: STORY_ID (US-XXX | BUG-XXX | TASK-XXX | SPIKE-XXX)
---

# Review design: $ARGUMENTS

Act as a senior architect. Review the proposed design **before** implementation.
Do not redesign and do not write code — only review.

## Preconditions

1. `$ARGUMENTS` must be a valid story ID present in `docs/backlog.md`.
2. `docs/stories/$ARGUMENTS/analysis.md` and `design.md` must exist.
   - If not, stop and ask the user to run `/analyze-story $ARGUMENTS` first.

## Read

- `docs/stories/$ARGUMENTS/analysis.md`
- `docs/stories/$ARGUMENTS/design.md`
- `docs/architecture.md`
- `docs/decisions.md`
- Relevant parts of `docs/business-rules.md`, `docs/api.md`,
  `docs/database-schema.md`, `docs/testing.md` if applicable.

## Evaluate

1. **Architectural consistency** — does the design fit the existing architecture and ADRs?
2. **Acceptance-criteria coverage** — is every criterion addressed?
3. **Risks** — anything that could block delivery or cause regressions.
4. **Dependencies** — are all dependencies identified and available?
5. **Testability** — can the result be validated against the criteria?
6. **Unnecessary complexity** — abstractions or layers not justified by requirements.
7. **Alternative approaches** — is there a simpler or safer path?

## Produce

Write **`docs/stories/$ARGUMENTS/design-review.md`** (Spanish):

```markdown
# $ARGUMENTS — Design Review

| Campo | Valor |
|---|---|
| **Fecha** | [YYYY-MM-DD] |

## Consistencia arquitectónica
...

## Cobertura de criterios de aceptación
...

## Riesgos
...

## Dependencias
...

## Testabilidad
...

## Complejidad innecesaria
...

## Enfoques alternativos
...

## Recomendaciones
1. ...

## Aprobación
- [ ] Approved — listo para implementar
- [ ] Approved with conditions — listar condiciones
- [ ] Rejected — listar motivos de bloqueo
```

Then update `docs/stories/$ARGUMENTS/status.md` (Phase → Design Review).

## Gate

> **GATE — Design review ready for `$ARGUMENTS`.**
> Review `design-review.md`. Approve to continue to Implementation.
