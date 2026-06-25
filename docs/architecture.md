# Arquitectura — [PROJECT_NAME]

> Describe la arquitectura del sistema y sus componentes principales.
> Actualízalo cuando cambien los límites de componentes o las decisiones
> estructurales. No dupliques aquí decisiones detalladas: enlázalas a
> `decisions.md`.

| Campo | Valor |
|---|---|
| **Última actualización** | [YYYY-MM-DD] |
| **Estilo arquitectónico** | [p. ej. monolito modular, microservicios, capas] |

---

## Visión general

Descripción de alto nivel del sistema y sus responsabilidades.

## Diagrama de componentes

```text
[Cliente] ──> [BACKEND_STACK] ──> [DATABASE]
                   │
                   └──> [Servicios externos]
```

(Sustituye por un diagrama representativo del sistema.)

## Componentes principales

| Componente | Responsabilidad | Tecnología |
|---|---|---|
| Frontend | ... | [FRONTEND_STACK] |
| Backend | ... | [BACKEND_STACK] |
| Persistencia | ... | [DATABASE] |
| ... | ... | ... |

## Flujos principales

Describe los flujos de datos o de control más relevantes.

1. ...

## Integraciones externas

| Sistema | Propósito | Protocolo |
|---|---|---|
| ... | ... | ... |

## Decisiones arquitectónicas relevantes

Enlaza a las ADR correspondientes en `decisions.md`.

- ADR-001 — ...

## Calidad y atributos no funcionales

Rendimiento, seguridad, escalabilidad, observabilidad, mantenibilidad.

- ...

## Deuda técnica conocida

- ...
