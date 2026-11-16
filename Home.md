# PersonApp — Servicio Web en Arquitectura Hexagonal

Documentación técnica del **Laboratorio 2 de Arquitectura de Software** (Pontificia Universidad Javeriana): implementación de un servicio web multimódulo con **Arquitectura Hexagonal (Puertos y Adaptadores)** y los patrones **Repository** y **Service**, sobre **Spring Boot**, **MariaDB**, **MongoDB**, **API REST (Swagger 3)** y **CLI**, completamente contenerizado con **Docker Compose**.

---

## Repositorio y Enlaces

| Recurso | Ubicación |
|---|---|
| Repositorio fuente | [KatheBravo/personapp-hexa-spring-boot](https://github.com/KatheBravo/personapp-hexa-spring-boot) |
| Plantilla base | [andres-karoll/personapp-hexa-spring-boot](https://github.com/andres-karoll/personapp-hexa-spring-boot) |
| Integración continua (CI) | [GitHub Actions](https://github.com/KatheBravo/personapp-hexa-spring-boot/actions) |

---

## Stack Tecnológico

| Componente | Versión | Rol |
|---|---|---|
| **Java (JDK)** | 21 LTS | Lenguaje base (migrado desde JDK 11) |
| **Spring Boot** | 4.1.2 | Framework principal (Spring 7, Hibernate 7, Spring Data MongoDB 5) |
| **Maven + Wrapper** | 3.9.11 | Construcción multimódulo (`./mvnw` / `mvnw.cmd`) |
| **MariaDB** | 11.8 LTS | Motor relacional (JPA / Hibernate) |
| **MongoDB** | 7.0 | Motor documental (`@DocumentReference`) |
| **springdoc-openapi** | 3.1.1 | Documentación OpenAPI 3 y Swagger UI |
| **Lombok** | 1.18.48 | Reducción de código repetitivo (`annotationProcessorPaths`) |
| **Docker & Compose** | Multi-stage + v2 | Contenerización de bases de datos, API REST y CLI |

---

## Mapa de Contenidos

1. **[Arquitectura Hexagonal](Arquitectura-Hexagonal)**: Diseño de los 7 módulos, puertos de entrada/salida, casos de uso y cambio de motor en caliente.
2. **[Modelo de Datos y Scripts](Modelo-de-Datos-y-Scripts)**: Esquema relacional, mapeo documental en MongoDB y scripts DDL/DML.
3. **[Mappers y Errores Corregidos](Mappers-y-Errores-Corregidos)**: Diagnóstico y solución de los bugs de la plantilla original (recursión infinita, retornos `null`, NPE, zona horaria UTC).
4. **[Upgrade Java 21 y Compatibilidad](Upgrade-Java-y-Compatibilidad)**: Guía de migración desde JDK 11 / Spring Boot 2.7 a JDK 21 / Spring Boot 4.1.2.
5. **[API REST y Swagger 3](API-REST-y-Swagger)**: Los 6 métodos CRUD por entidad, 23 endpoints REST, manejo global de errores y OpenAPI 3.
6. **[Aplicación CLI y Agregación](Aplicacion-CLI-y-Agregacion)**: Menú interactivo por consola, validación de agregación y flujo directo desde Persona.
7. **[Contenerización y Despliegue](Contenerizacion-y-Despliegue)**: `Dockerfile` multi-etapa, `docker-compose.yml` y ejecución local o en contenedores.
8. **[Pruebas y CI](Pruebas-y-CI)**: Pruebas unitarias en memoria, pruebas de integración REST/CLI y flujo en GitHub Actions.
