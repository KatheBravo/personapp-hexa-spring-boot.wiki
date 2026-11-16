# Arquitectura Hexagonal (Puertos y Adaptadores)

PersonApp separa estrictamente la lógica de negocio de los detalles de infraestructura (web, consola y motores de persistencia) mediante **7 módulos Maven**.

---

## Estructura de Módulos y Regla de Dependencia

```mermaid
flowchart LR
    REST["rest-input-adapter\n(Controladores + Swagger)"] --> APP["application\n(Puertos IN/OUT + Casos de Uso)"]
    CLI["cli-input-adapter\n(Menús de Consola)"] --> APP
    MARIA["maria-output-adapter\n(JPA + MariaDB)"] --> APP
    MONGO["mongo-output-adapter\n(Spring Data + MongoDB)"] --> APP
    APP --> DOM["domain\n(Entidades + Reglas)"]
    APP --> COM["common\n(Anotaciones, Excepciones, DatabaseOption)"]
    REST --> MARIA
    REST --> MONGO
    CLI --> MARIA
    CLI --> MONGO
```

> **Principio clave:** `domain` no depende de Spring ni de ninguna base de datos. `application` solo conoce `domain` y `common`. Los adaptadores dependen del núcleo, nunca al revés.

### Responsabilidad de cada módulo

| Módulo | Responsabilidad |
|---|---|
| `common` | Anotaciones de dominio (`@Adapter`, `@Port`, `@UseCase`, `@Mapper`), excepciones (`AlreadyExistException`, `NoExistException`, `InvalidDataException`, `InvalidOptionException`) y el enum `DatabaseOption`. |
| `domain` | Entidades puras (`Person`, `Profession`, `Phone`, `Study`, `Gender`) y sus reglas de validación intrínsecas (`isValidAge`, `isValidName`, `isValidNumber`, `isValidGraduationDate`, etc.). |
| `application` | Puertos de entrada (`*InputPort`), puertos de salida (`*OutputPort`) y casos de uso (`PersonUseCase`, `ProfessionUseCase`, `PhoneUseCase`, `StudyUseCase`) que implementan el patrón **Service**. |
| `maria-output-adapter` | Implementa los puertos de salida usando entidades JPA (`*Entity`), repositorios Spring Data JPA (patrón **Repository**) y mappers (`*MapperMaria`). |
| `mongo-output-adapter` | Implementa los mismos puertos de salida usando documentos (`*Document`), repositorios `MongoRepository`, configuración UTC (`MongoConfig`) y mappers (`*MapperMongo`). |
| `rest-input-adapter` | Aplicación Spring Boot WebMVC que expone la API REST (`/api/v1/...`), Swagger 3 (`/swagger-ui.html`) y traduce excepciones a códigos HTTP en `GlobalExceptionHandler`. |
| `cli-input-adapter` | Aplicación Spring Boot de consola (`CommandLineRunner`) sin servidor web, con menús interactivos para los 4 módulos. |

---

## Patrones Repository y Service

- **Repository (Adaptadores de salida):** `PersonaRepositoryMaria`, `PersonaRepositoryMongo` y sus equivalentes para profesión, teléfono y estudio abstraen el acceso a cada motor. Los adaptadores (`PersonOutputAdapterMaria`, `PersonOutputAdapterMongo`, etc.) traducen entre entidades/documentos y el dominio.
- **Service (Casos de uso en `application`):** `PersonUseCase`, `ProfessionUseCase`, `PhoneUseCase` y `StudyUseCase` orquestan las validaciones de negocio, verifican existencia de entidades relacionadas (dueño del teléfono, persona y profesión del estudio) y delegan la persistencia al puerto de salida.

---

## Cambio de Motor en Tiempo de Ejecución (Hot-Swapping)

Cada puerto de salida tiene dos beans registrados con nombre explícito:
- `personOutputAdapterMaria` / `personOutputAdapterMongo`
- `professionOutputAdapterMaria` / `professionOutputAdapterMongo`
- `phoneOutputAdapterMaria` / `phoneOutputAdapterMongo`
- `studyOutputAdapterMaria` / `studyOutputAdapterMongo`

Los adaptadores de entrada reciben ambas implementaciones por constructor con `@Qualifier` y, en cada petición o selección de menú, crean una instancia local del caso de uso con el motor elegido (`DatabaseOption.MARIA` o `DatabaseOption.MONGO`):

```java
private PersonInputPort setPersonOutputPortInjection(DatabaseOption dbOption) {
    return dbOption == DatabaseOption.MARIA
            ? new PersonUseCase(personOutputPortMaria)
            : new PersonUseCase(personOutputPortMongo);
}
```

Al ser una variable local por operación (en lugar de un atributo compartido del singleton Spring), dos peticiones HTTP concurrentes dirigidas a motores distintos no interfieren entre sí.
