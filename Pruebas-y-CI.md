# Pruebas y Pipeline de Integración Continua (CI)

PersonApp valida su funcionamiento en tres niveles: **pruebas unitarias**, **pruebas de integración REST + Swagger**, **pruebas automatizadas de CLI** y **pipeline CI en GitHub Actions**.

---

## 1. Pruebas Unitarias (`mvn test` / `./mvnw test`)

- **Total:** 19 pruebas unitarias en `domain` y `application`.
- **`DomainRulesTest`:** valida reglas puras de negocio (edad no negativa, longitud de nombres, formato numérico de teléfonos entre 7 y 15 dígitos, fecha de grado no futura).
- **`PersonUseCaseTest` y `PhoneAndStudyUseCaseTest`:** prueban los casos de uso con adaptadores en memoria (`InMemoryPorts`) sin requerir Spring, MariaDB ni MongoDB, verificando duplicados (`AlreadyExistException`), inexistentes (`NoExistException`), validaciones (`InvalidDataException`) y cambio de puerto de salida en tiempo de ejecución.

---

## 2. Pruebas de Integración REST (`scripts/prueba-integracion.sh`)

Ejecuta **87 verificaciones** reales contra la API REST (`http://localhost:3000`):
- Disponibilidad de Swagger UI (`/swagger-ui.html`) y OpenAPI JSON (`/api-docs`) con las 23 rutas.
- Validación de motor inválido (`400 BAD_REQUEST`).
- Lectura de los datos sembrados por DML en MariaDB y MongoDB.
- Creación, edición, eliminación y borrado en cascada en MariaDB y luego en MongoDB **sin reiniciar la API**.
- Validación de códigos `400`, `404` y `409`, y lectura exacta de fechas `LocalDate` sin desfase por zona horaria.

---

## 3. Pruebas Automatizadas de CLI (`scripts/prueba-cli.sh`)

Alimenta la entrada estándar de `cli-input-adapter` con una secuencia de comandos de usuario y verifica **11 aserciones**:
- Listado, creación, búsqueda y eliminación en MariaDB.
- Cambio de motor a MongoDB en la misma sesión.
- Consulta de teléfonos de una persona, conteo de profesiones y búsqueda de estudios en MongoDB.
- Salida limpia con código `0`.

---

## 4. Pipeline en GitHub Actions (`.github/workflows/build.yml`)

En cada `push` o `pull_request`:
1. **Job `build`:** compila los 7 módulos con JDK 21, ejecuta las 19 pruebas unitarias y sube los JAR ejecutables.
2. **Job `integracion`:** levanta el entorno con `docker compose`, verifica la carga de datos DDL/DML en MariaDB y MongoDB, ejecuta `prueba-integracion.sh`, toma capturas headless de Swagger UI con Chrome, ejecuta `prueba-cli.sh` y guarda logs y evidencias como artefacto.
