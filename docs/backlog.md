# Backlog — [PROJECT_NAME]

> Backlog basado en *stories*. Cada elemento tiene un **ID estable** que se usa
> en todo el flujo de trabajo (`/run-story US-XXX`). Generado y mantenido con
> `/create-backlog` y `/refine-backlog`. No inventes requisitos: marca lo
> incierto como **Pending clarification**.

| Campo | Valor |
|---|---|
| **Última actualización** | [YYYY-MM-DD] |

---

## Convenciones

**Tipos de elemento**

- `US-XXX` — historia de usuario
- `BUG-XXX` — defecto
- `TASK-XXX` — tarea técnica
- `SPIKE-XXX` — investigación / exploración

**Prioridades:** `P0` crítica · `P1` alta · `P2` media · `P3` baja

**Estados:** `Pending` · `In Progress` · `Blocked` · `Done` · `Cancelled`

---

## Resumen

| ID | Título | Tipo | Prioridad | Puntos | Estado |
|---|---|---|---|---|---|
| US-001 | ... | US | P0 | 2 | Pending |

---

## US-001 — Título breve

Como [rol],
quiero [funcionalidad],
para [beneficio].

| Field | Value |
|---|---|
| **Priority** | P0 |
| **Story Points** | 2 |
| **Feature** | F-01-01 |
| **Dependencies** | None |
| **Risk** | None |
| **Status** | Pending |

### Acceptance Criteria

- [ ] Criterio 1
- [ ] Criterio 2

### Notes

- ...

---

## TASK-001 — Título breve

Tarea técnica: [descripción del trabajo técnico necesario].

| Field | Value |
|---|---|
| **Priority** | P1 |
| **Story Points** | 1 |
| **Feature** | F-01-01 |
| **Dependencies** | None |
| **Risk** | None |
| **Status** | Pending |

### Acceptance Criteria

- [ ] Criterio 1

### Notes

- ...

---

## BUG-001 — Título breve

**Síntoma:** [qué falla].
**Esperado:** [comportamiento correcto].

| Field | Value |
|---|---|
| **Priority** | P1 |
| **Story Points** | 1 |
| **Feature** | — |
| **Dependencies** | None |
| **Risk** | None |
| **Status** | Pending |

### Acceptance Criteria

- [ ] El defecto ya no se reproduce
- [ ] Existe un test que cubre el caso

### Notes

- Pasos para reproducir: ...

---

## SPIKE-001 — Título breve

**Pregunta a responder:** [qué incertidumbre se quiere resolver].

| Field | Value |
|---|---|
| **Priority** | P2 |
| **Story Points** | 2 |
| **Feature** | — |
| **Dependencies** | None |
| **Risk** | None |
| **Status** | Pending |

### Acceptance Criteria

- [ ] Se documenta una conclusión y una recomendación
- [ ] Se crean las stories de seguimiento necesarias

### Notes

- Time-box: ...

---

<!-- Copia el bloque correspondiente (US / TASK / BUG / SPIKE) para cada nuevo elemento. -->
