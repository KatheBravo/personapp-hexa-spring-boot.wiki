# API REST y Swagger 3 (OpenAPI 3)

La API REST se expone en el puerto `3000` (configurable con `--server.port`). Todos los errores de negocio, validación o formato se interceptan en `GlobalExceptionHandler` devolviendo `{ "status", "description", "date" }`.

- **Swagger UI:** `http://localhost:3000/swagger-ui.html`
- **Especificación OpenAPI (JSON):** `http://localhost:3000/api-docs`

---

## Los 6 Métodos Base del CRUD (3 Lectura + 3 Escritura)

Cada módulo implementa en sus puertos (`*InputPort`, `*OutputPort`) y casos de uso (`*UseCase`) los 6 métodos exigidos:

- **3 métodos de lectura:**
  1. `findAll()` — listar todos los registros.
  2. `findOne(...)` — buscar por llave primaria (simple o compuesta).
  3. `count()` — contar los registros en el motor seleccionado.
  *(Adicionalmente, `PersonInputPort` expone `getPhones` y `getStudies`, y `ProfessionInputPort` expone `getStudies`).*
- **3 métodos de escritura:**
  4. `create(...)` — validar reglas de negocio, verificar unicidad/referencias y guardar.
  5. `edit(...)` — verificar existencia, conservar la llave primaria y actualizar.
  6. `drop(...)` — verificar existencia y eliminar (con cascada lógica o referencial).

---

## Catálogo de Endpoints (23 rutas)

En las rutas `GET` y `DELETE`, `{database}` acepta `MARIA`, `MONGO`, `MariaDB` o `MongoDB` (insensible a mayúsculas). En `POST` y `PUT`, el motor se envía en el campo `database` del JSON.

| Recurso | Método | Ruta | Operación |
|---|---|---|---|
| **Persona** | `GET` | `/api/v1/persona/{database}` | Listar personas |
| | `GET` | `/api/v1/persona/{database}/count` | Contar personas |
| | `GET` | `/api/v1/persona/{database}/{cc}` | Buscar persona por cédula |
| | `GET` | `/api/v1/persona/{database}/{cc}/telefonos` | Listar teléfonos de la persona |
| | `GET` | `/api/v1/persona/{database}/{cc}/estudios` | Listar estudios de la persona |
| | `POST` | `/api/v1/persona` | Crear persona (`201`) |
| | `PUT` | `/api/v1/persona/{cc}` | Editar persona |
| | `DELETE` | `/api/v1/persona/{database}/{cc}` | Eliminar persona (en cascada) |
| **Profesión** | `GET` | `/api/v1/profesion/{database}` | Listar profesiones |
| | `GET` | `/api/v1/profesion/{database}/count` | Contar profesiones |
| | `GET` | `/api/v1/profesion/{database}/{id}` | Buscar profesión |
| | `GET` | `/api/v1/profesion/{database}/{id}/estudios` | Listar estudios de la profesión |
| | `POST` | `/api/v1/profesion` | Crear profesión (`201`) |
| | `PUT` | `/api/v1/profesion/{id}` | Editar profesión |
| | `DELETE` | `/api/v1/profesion/{database}/{id}` | Eliminar profesión (en cascada) |
| **Teléfono** | `GET` | `/api/v1/telefono/{database}` | Listar teléfonos |
| | `GET` | `/api/v1/telefono/{database}/count` | Contar teléfonos |
| | `GET` | `/api/v1/telefono/{database}/{numero}` | Buscar teléfono |
| | `POST` | `/api/v1/telefono` | Crear teléfono (dueño debe existir, `201`) |
| | `PUT` | `/api/v1/telefono/{numero}` | Editar operador o dueño |
| | `DELETE` | `/api/v1/telefono/{database}/{numero}` | Eliminar teléfono |
| **Estudio** | `GET` | `/api/v1/estudio/{database}` | Listar estudios |
| | `GET` | `/api/v1/estudio/{database}/count` | Contar estudios |
| | `GET` | `/api/v1/estudio/{database}/{ccPersona}/{idProfesion}` | Buscar estudio por llave compuesta |
| | `POST` | `/api/v1/estudio` | Crear estudio (persona y profesión deben existir, `201`) |
| | `PUT` | `/api/v1/estudio/{ccPersona}/{idProfesion}` | Editar fecha de grado y universidad |
| | `DELETE` | `/api/v1/estudio/{database}/{ccPersona}/{idProfesion}` | Eliminar estudio |

---

## Códigos de Respuesta HTTP (`GlobalExceptionHandler`)

| Código | Causa |
|---|---|
| `200 OK` | Lectura, edición o eliminación exitosa |
| `201 Created` | Creación exitosa (`POST`) |
| `400 Bad Request` | Motor inválido (`InvalidOptionException`), reglas de dominio incumplidas (`InvalidDataException`), JSON mal formado o tipo de parámetro inválido |
| `404 Not Found` | El registro o una entidad relacionada (dueño, persona, profesión) no existe (`NoExistException`) |
| `409 Conflict` | Llave primaria duplicada (`AlreadyExistException`) |
| `500 Internal Server Error` | Error inesperado de infraestructura (ej. base de datos caída) |
