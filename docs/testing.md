# Estrategia de pruebas — [PROJECT_NAME]

> Estrategia y comandos de prueba del proyecto. Agnóstico de framework: usa
> `[TEST_COMMAND]` como marcador. Las fases de validación de las stories se
> apoyan en este documento.

| Campo | Valor |
|---|---|
| **Última actualización** | [YYYY-MM-DD] |

---

## Niveles de prueba

| Nivel | Objetivo | Herramienta |
|---|---|---|
| Unitarias | Lógica aislada | [TEST_FRAMEWORK] |
| Integración | Componentes combinados | ... |
| Extremo a extremo (E2E) | Flujos de usuario | ... |
| Manuales | Verificación exploratoria | — |

## Comandos

| Acción | Comando |
|---|---|
| Ejecutar todas las pruebas | `[TEST_COMMAND]` |
| Compilar / construir | `[BUILD_COMMAND]` |
| Arrancar la aplicación | `[RUN_COMMAND]` |
| Cobertura | `[COVERAGE_COMMAND]` |

## Criterios de cobertura

- Objetivo de cobertura: [p. ej. 80% en lógica de negocio]
- Reglas de negocio críticas (`BR-XXX`) deben tener pruebas asociadas.

## Datos de prueba

Cómo se generan o cargan los datos de prueba (fixtures, seeds, factories).

- ...

## Validación de stories

Cada story se valida contra sus *Acceptance Criteria*. La validación distingue:

- **Validación técnica:** la solución compila, pasa pruebas y linters.
- **Validación funcional:** los criterios de aceptación se cumplen.
- **Validación documental:** la documentación afectada está actualizada.

## Definición de Hecho (Definition of Done)

- [ ] Todos los criterios de aceptación pasan.
- [ ] Existen pruebas automatizadas relevantes y pasan.
- [ ] Sin regresiones detectadas.
- [ ] Documentación afectada actualizada.
