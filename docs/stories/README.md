# Stories

Esta carpeta contiene los **artefactos de ejecución** de cada elemento del
backlog. Cada story tiene su propia subcarpeta, nombrada con su ID estable
(`US-XXX`, `BUG-XXX`, `TASK-XXX`, `SPIKE-XXX`).

## Estructura por story

Al ejecutar una story (`/run-story STORY_ID` o las fases individuales) se crea:

```text
docs/stories/STORY_ID/
├── analysis.md         Análisis del problema y objetivo
├── design.md           Diseño propuesto
├── design-review.md    Revisión del diseño (gate)
├── implementation.md   Resumen de la implementación
├── validation.md       Resultado de la validación
├── retrospective.md    Cierre y lecciones aprendidas
└── status.md           Estado actual de la story (fuente rápida de verdad)
```

## Flujo

`Analysis → Design Review → Implementation → Validation → Retrospective`

Cada fase termina en una *gate*: Claude se detiene y espera aprobación
explícita antes de continuar.

## Plantillas

Las plantillas reutilizables de estos artefactos están en
[`docs/templates/`](../templates/).

> Esta carpeta se entrega vacía (solo este README) en el kit. Las
> subcarpetas de stories se crean al ejecutar cada story.
