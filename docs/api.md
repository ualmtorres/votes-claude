# API — [PROJECT_NAME]

> Contratos de la API del proyecto. Agnóstico de protocolo (REST, GraphQL,
> gRPC, etc.). Documenta endpoints, formatos y errores. Mantenlo sincronizado
> con la implementación.

| Campo | Valor |
|---|---|
| **Estilo** | [REST / GraphQL / gRPC / ...] |
| **Base URL** | [BASE_URL] |
| **Autenticación** | [AUTH_METHOD] |
| **Última actualización** | [YYYY-MM-DD] |

---

## Convenciones

- Formato de datos: [JSON / Protobuf / ...]
- Versionado: ...
- Paginación: ...
- Manejo de errores: ...

## Endpoints

### [Nombre del recurso]

#### `GET /recurso`

- **Descripción:** ...
- **Parámetros:** ...
- **Respuesta 200:**

```json
{ "example": "..." }
```

- **Errores:** 400, 401, 404, 500

#### `POST /recurso`

- **Descripción:** ...
- **Cuerpo:**

```json
{ "example": "..." }
```

- **Respuesta 201:** ...

## Modelos de datos (DTOs)

| Modelo | Campos | Notas |
|---|---|---|
| ... | ... | ... |

## Códigos de error

| Código | Significado | Cuándo se produce |
|---|---|---|
| 400 | Solicitud inválida | ... |
| 401 | No autorizado | ... |
| 404 | No encontrado | ... |
| 500 | Error interno | ... |
