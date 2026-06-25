# Migración futura: de comandos a *skills*

> Documento de referencia. Explica cómo el sistema de comandos de este kit
> podría migrarse en el futuro a **Claude Code skills**. **No** migres
> todavía: los comandos son el mecanismo soportado por el kit en la versión
> actual.

---

## 1. Situación actual

El flujo de trabajo se implementa con **slash commands** en
`.claude/commands/`. Cada fase del ciclo de una story es un comando:

`onboard-project`, `create-backlog`, `refine-backlog`, `analyze-story`,
`review-design`, `implement-story`, `validate-story`, `retrospective`,
`run-story`.

Ventajas actuales:

- Simplicidad: un fichero Markdown por comando.
- Transparencia: el usuario invoca explícitamente cada fase.
- Portabilidad: no requiere configuración adicional.

> **Nota.** El kit usa actualmente `.claude/commands/`. Según el
> entorno, Claude Code puede mostrar estos comandos en la **misma interfaz de
> invocación que las *skills*** (al escribir `/`). Esto es **esperado**: son
> comandos, no *skills*. Todavía **no** se ha realizado ninguna migración; este
> documento describe únicamente cómo podría hacerse en el futuro.

## 2. ¿Qué es una *skill*?

Una *skill* es una capacidad empaquetada y descrita que Claude puede
**seleccionar automáticamente** cuando la tarea encaja, en lugar de requerir
una invocación explícita. Suele incluir metadatos (cuándo aplicarla),
instrucciones y, opcionalmente, recursos auxiliares.

## 3. Diferencias clave comando ↔ skill

| Aspecto | Comando (`/run-story`) | Skill |
|---|---|---|
| Activación | Explícita por el usuario | Automática por relevancia |
| Descubrimiento | El usuario debe conocerlo | Claude lo propone |
| Granularidad | Una acción por comando | Capacidad con lógica de selección |
| Metadatos | Mínimos | Descripción de cuándo aplicar |

## 4. Estrategia de migración recomendada

1. **Estabilizar primero.** No migres hasta que los comandos estén probados y
   el equipo confíe en el flujo.
2. **Migración incremental.** Empieza por capacidades transversales (p. ej.
   "analizar una story") y deja la orquestación (`run-story`) para el final.
3. **Conservar las *gates*.** Las puertas de aprobación deben mantenerse: una
   skill no debe saltarse validación ni retrospectiva.
4. **Mapear artefactos.** Cada skill debe seguir produciendo los mismos
   artefactos en `docs/stories/STORY_ID/`.
5. **Convivencia temporal.** Comandos y skills pueden coexistir durante la
   transición; documenta cuál es la vía recomendada en cada momento.

## 5. Mapeo propuesto comando → skill

| Comando actual | Skill futura (propuesta) | Disparador típico |
|---|---|---|
| `analyze-story` | `story-analysis` | "analiza la story US-XXX" |
| `review-design` | `design-review` | "revisa el diseño de US-XXX" |
| `implement-story` | `story-implementation` | "implementa US-XXX" |
| `validate-story` | `story-validation` | "valida US-XXX" |
| `retrospective` | `story-retrospective` | "cierra y haz retro de US-XXX" |
| `run-story` | `story-orchestrator` | "ejecuta el ciclo completo de US-XXX" |
| `create-backlog` | `backlog-generation` | "genera el backlog" |
| `refine-backlog` | `backlog-refinement` | "refina el backlog" |
| `onboard-project` | `project-onboarding` | "incorpora este proyecto al flujo" |

## 6. Riesgos de migrar demasiado pronto

- Pérdida de control explícito sobre las *gates*.
- Activaciones inesperadas en momentos no deseados.
- Mayor dificultad para depurar el flujo.

## 7. Criterios para decidir migrar

Migra cuando se cumplan, al menos:

- [ ] El flujo de comandos es estable y está documentado.
- [ ] El equipo entiende bien cada fase.
- [ ] Existe consenso sobre los disparadores de cada capacidad.
- [ ] Se mantiene la garantía de las *gates* de aprobación.
