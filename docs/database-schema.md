# Esquema de datos — [PROJECT_NAME]

> Modelo de datos del proyecto. Agnóstico de motor: usa `[DATABASE]` como
> marcador. Documenta entidades, relaciones e índices relevantes. Actualízalo
> cuando cambie el modelo.

| Campo | Valor |
|---|---|
| **Motor** | [DATABASE] |
| **Última actualización** | [YYYY-MM-DD] |

---

## Modelo conceptual

```text
[Entidad A] 1 ──── N [Entidad B]
```

(Sustituye por el diagrama entidad-relación del proyecto.)

## Entidades

### [Entidad]

| Campo | Tipo | Restricciones | Descripción |
|---|---|---|---|
| id | ... | PK | Identificador |
| ... | ... | ... | ... |

- **Relaciones:** ...
- **Índices:** ...
- **Notas:** ...

## Relaciones

| Origen | Destino | Cardinalidad | Regla de integridad |
|---|---|---|---|
| ... | ... | 1:N | ... |

## Migraciones y versionado

Estrategia de evolución del esquema (migraciones, seeds, datos de prueba).

- ...

## Datos de referencia

Catálogos o datos maestros necesarios.

- ...
