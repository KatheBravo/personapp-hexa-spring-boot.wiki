# Contenerización y Despliegue

El proyecto incluye contenerización completa para **las bases de datos y la aplicación Java** (API REST y CLI) mediante un `Dockerfile` multi-etapa y `docker-compose.yml`.

---

## Arquitectura de Contenedores (`docker-compose.yml`)

| Servicio | Imagen / Target | Puerto | Descripción |
|---|---|---|---|
| `mariadb` | `mariadb:11.8` | `3307:3306` | Base relacional; ejecuta `persona_ddl_maria.sql` y `persona_dml_maria.sql` al crearse. |
| `mongodb` | `mongo:7.0` | `27017:27017` | Base documental; ejecuta `persona_ddl_mongo.js` y `persona_dml_mongo.js` al crearse. |
| `personapp-rest` | `Dockerfile` (target `rest`) | `3000:3000` | API REST + Swagger 3. Espera a que MariaDB y MongoDB estén `healthy`. |
| `personapp-cli` | `Dockerfile` (target `cli`) | — | Consola interactiva bajo `profiles: ["cli"]`. |

Dentro de la red de Docker Compose, `personapp-rest` y `personapp-cli` se conectan usando los nombres de servicio (`mariadb:3306` y `mongodb:27017`) sobrescritos mediante variables de entorno (`SPRING_DATASOURCE_URL`, `SPRING_MONGODB_HOST`, etc.), manteniendo `localhost` en `application.properties` para desarrollo local.

---

## Despliegue Completo con Docker Compose (Recomendado)

```bash
# 1. Construir e iniciar MariaDB, MongoDB y la API REST
docker compose up -d --build

# 2. Verificar que todos los contenedores estén activos y saludables
docker compose ps

# 3. Ejecutar la aplicación de consola (CLI) conectada a los mismos contenedores
docker compose run --rm personapp-cli
```

Para reiniciar las bases de datos desde cero (volviendo a correr DDL y DML):

```bash
docker compose down -v
docker compose up -d --build
```

---

## Compilación y Ejecución Local (con Maven Wrapper)

No es necesario tener Maven instalado globalmente gracias al wrapper incluido (`./mvnw` en Linux/macOS o `mvnw.cmd` en Windows):

```bash
# Levantar solo las bases de datos
docker compose up -d mariadb mongodb

# Compilar los 7 módulos y ejecutar pruebas unitarias
./mvnw clean verify        # En Windows: .\mvnw.cmd clean verify

# Ejecutar API REST localmente
java -jar rest-input-adapter/target/rest-input-adapter-1.0.0.jar

# Ejecutar CLI localmente
java -jar cli-input-adapter/target/cli-input-adapter-1.0.0.jar
```
