# claude-project-migration-kit

Kit reutilizable para **incorporar un protocolo de trabajo profesional con
Claude Code a un proyecto que ya tiene código.** No sirve para crear
aplicaciones desde cero: parte de una base de código existente y construye
sobre ella un protocolo de trabajo, un sistema de documentación estructurado,
comandos personalizados y un flujo de trabajo basado en *stories*.

---

## 1. ¿Qué es este kit?

Es un punto de partida genérico para que un equipo **adopte** Claude Code de
forma eficiente sobre un proyecto existente, con **memoria de proyecto
persistente**. A diferencia de un kit de arranque desde cero, su entrada no es
una idea hipotética: es el propio repositorio. Incluye:

- un `CLAUDE.md` reutilizable (protocolo operativo de Claude);
- un sistema de documentación en `docs/`;
- comandos personalizados en `.claude/commands/`;
- un flujo de trabajo por *stories* (`/run-story US-XXX`);
- incorporación del proyecto existente (`/onboard-project`): análisis directo
  del código (stack, arquitectura, tests, despliegue) combinado con una
  entrevista guiada solo para lo que el código no puede revelar;
- generación de backlog que distingue features nuevas de **huecos
  detectados** en el código existente (tests faltantes, reglas de negocio no
  documentadas, deuda técnica);
- prácticas de memoria de sesión y retrospectivas;
- una ruta de migración futura de comandos a *skills*.

Es **agnóstico de tecnología**: no asume React, FastAPI, MySQL, Docker ni
ningún stack concreto. Todo se expresa con marcadores como `[BACKEND_STACK]`,
`[DATABASE]` o `[TEST_COMMAND]` para lo que no pueda inferirse del código.

---

## 2. ¿Para quién es?

Para equipos que ya tienen una aplicación en desarrollo o producción y quieren
empezar a trabajar con Claude Code de forma estructurada, especialmente:

- aplicaciones heredadas con poca o ninguna documentación;
- proyectos con equipo nuevo que necesita entender el sistema rápido;
- aplicaciones web, APIs o sistemas orientados a datos ya en marcha;
- proyectos académicos o docentes que retoman código previo.

Si lo que necesitas es **arrancar un proyecto desde cero**, este kit no es el
adecuado: usa un starter kit greenfield en su lugar.

---

## 3. Cómo usarlo sobre tu proyecto existente

```bash
# Dentro del repositorio de tu proyecto existente:
git clone <url-de-este-kit> /tmp/migration-kit
cp -r /tmp/migration-kit/CLAUDE.md /tmp/migration-kit/docs /tmp/migration-kit/.claude tu-proyecto/
cd tu-proyecto
```

A partir de aquí, trabaja con Claude Code dentro de tu repositorio. El código
de la aplicación ya existente convive con la documentación y los comandos que
añade este kit.

---

## 4. Primeros pasos recomendados

1. Lee `CLAUDE.md` para entender el protocolo de trabajo.
2. Rellena `docs/migration-brief.md` con lo que ya sabes de tu proyecto (puede
   quedar incompleto).
3. Ejecuta `/onboard-project` para que Claude analice el código existente y
   genere la documentación inicial.
4. Genera el backlog con `/create-backlog` y mejóralo con `/refine-backlog`.
5. Ejecuta tu primera *story* con `/run-story US-001`.

---

## 5. Cómo rellenar `docs/migration-brief.md`

El *brief* es la **entrada inicial** del proyecto, pero aquí no describe una
app hipotética: describe la app **ya existente** y por qué se quiere adoptar
este protocolo de trabajo ahora. Responde, con tus palabras, a las secciones
de la plantilla: descripción de la app, motivación de la adopción, estado
conocido del código, dolores y riesgos actuales, objetivos, no-objetivos,
áreas prioritarias, restricciones, equipo y preguntas abiertas.

No necesitas que esté perfecto: `/onboard-project` completará lo que falte
analizando el código directamente y, solo para lo que el código no revela,
mediante una entrevista guiada.

---

## 6. Cómo ejecutar `/onboard-project`

`/onboard-project`:

1. Lee `CLAUDE.md` y `docs/migration-brief.md`.
2. **Analiza el código existente**: estructura, dependencias, stack real,
   tests, CI/CD, despliegue, esquema de datos y APIs ya implementadas.
3. Solo entrevista al usuario sobre lo que el código no puede revelar
   (intención de negocio, riesgos, objetivos de la adopción, prioridades).
4. Genera/actualiza la documentación base **como-construido**
   (`project-context.md`, `architecture.md`, `business-rules.md`,
   `database-schema.md`, `api.md`, `roadmap.md`, `backlog.md`, `testing.md`,
   `deployment.md`, `task-tracking.md`, `project-log.md`), marcando lo
   inferido del código como pendiente de confirmar.
5. **No** implementa ni refactoriza código.
6. Termina con un resumen de lo generado, un resumen del *discovery* (stack
   detectado, huecos encontrados) y la documentación a revisar.

---

## 7. Cómo crear y refinar el backlog

- `/create-backlog` — identifica *features* nuevas **y** convierte en
  *stories* los huecos detectados durante `/onboard-project` (tests
  faltantes, reglas de negocio sin documentar, deuda técnica relevante).
  Genera ítems (`US-XXX`, `TASK-XXX`, `BUG-XXX`, `SPIKE-XXX`) con prioridad,
  puntos, dependencias, riesgos, estado y criterios de aceptación. No inventa
  requisitos: marca lo incierto como **Pending clarification**.
- `/refine-backlog` — mejora el backlog existente antes de implementar: detecta
  *stories* vagas, criterios de aceptación ausentes, dependencias no
  declaradas y *stories* demasiado grandes; sugiere divisiones y registra un
  breve informe en `docs/task-tracking.md`.

---

## 8. Cómo ejecutar una story con `/run-story US-XXX`

`/run-story US-XXX` orquesta el ciclo completo y **se detiene en una puerta
(gate)** tras cada fase, esperando tu aprobación explícita:

1. **Analysis** → `analysis.md`, `design.md`
2. **Design Review** → `design-review.md`
3. **Implementation** → `implementation.md`
4. **Validation** → `validation.md`
5. **Retrospective** → `retrospective.md`

Todos los artefactos se guardan en `docs/stories/US-XXX/` junto con
`status.md`.

También puedes ejecutar cada fase por separado:
`/analyze-story US-XXX`, `/review-design US-XXX`, `/implement-story US-XXX`,
`/validate-story US-XXX`, `/retrospective US-XXX`.

---

## 9. Modo estricto vs. modo rápido

- **Modo estricto (por defecto).** Las cinco fases se ejecutan por separado,
  cada una con su *gate*. Recomendado para trabajo complejo, arriesgado o poco
  claro.
- **Modo rápido** — `/run-story US-XXX --fast`. Cadencia más ligera para
  *stories* pequeñas y de bajo riesgo: combina análisis y revisión de diseño,
  pero **siempre** produce un plan antes de implementar, **siempre** valida
  antes de la retrospectiva y **nunca** realiza cambios no relacionados.

Reglas que se mantienen en ambos modos: no saltar la validación, no cerrar sin
retrospectiva, no implementar IDs inexistentes en el backlog, no inventar
requisitos y no avanzar de una *gate* sin aprobación.

---

## 10. Cómo funciona la memoria del proyecto

La conversación **no** es la memoria del proyecto. El conocimiento reutilizable
se guarda en `docs/`:

- decisiones técnicas → `docs/decisions.md`;
- arquitectura → `docs/architecture.md`;
- errores y aprendizajes → `docs/lessons-learned.md`;
- estado y progreso → `docs/task-tracking.md`, `docs/roadmap.md`;
- historia → `docs/project-log.md`, `docs/session-summaries/`.

Así, cualquier sesión futura (o cualquier persona del equipo) recupera el
contexto sin depender del historial de chat.

---

## 11. Cómo evolucionar el kit

- Ajusta `CLAUDE.md` y las plantillas de `docs/` a las convenciones de tu equipo.
- Añade o modifica comandos en `.claude/commands/`.
- Cuando el equipo quiera dar el salto, consulta
  `docs/future-skills-migration.md` para migrar los comandos a *skills*.
- Actualiza `VERSION` y `CHANGELOG.md` al publicar cambios del propio kit.

---

## 12. Ejemplo práctico de uso

```text
# 1. Describe el proyecto existente
edita docs/migration-brief.md

# 2. Incorpora el proyecto al flujo (analiza el código + entrevista guiada)
/onboard-project

# 3. Genera y refina el backlog (features nuevas + huecos detectados)
/create-backlog
/refine-backlog

# 4. Ejecuta la primera story (modo estricto)
/run-story US-001
#   → revisa analysis.md y design.md, aprueba la gate
#   → revisa design-review.md, aprueba la gate
#   → revisa implementation.md, aprueba la gate
#   → revisa validation.md, aprueba la gate
#   → revisa retrospective.md y el commit propuesto

# 5. Una story pequeña en modo rápido
/run-story TASK-014 --fast
```

---

## Estructura del repositorio

```text
CLAUDE.md            Protocolo operativo de Claude (inglés)
README.md            Esta guía (español)
VERSION              Versión del kit
CHANGELOG.md         Historial de cambios del kit
docs/                Sistema de documentación (plantillas en español)
.claude/commands/    Comandos personalizados (inglés)
```

---

## Nota sobre comandos y *skills*

Este kit implementa su flujo de trabajo con **comandos** en
`.claude/commands/`. Según el entorno de Claude Code, esos comandos pueden
aparecer en la **misma interfaz de invocación que las *skills*** (por ejemplo,
al escribir `/`). Es un comportamiento **esperado**: siguen siendo comandos,
no se han migrado a *skills*. La ruta de migración futura está descrita en
[`docs/future-skills-migration.md`](docs/future-skills-migration.md).

---

Versión del kit: ver [`VERSION`](VERSION) · Cambios: ver
[`CHANGELOG.md`](CHANGELOG.md).
