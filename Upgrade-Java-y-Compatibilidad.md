# Upgrade de Java 11 / Spring Boot 2.7 a Java 21 / Spring Boot 4.1.2

El enunciado base partía de una plantilla en **JDK 11** y **Spring Boot 2.7.x**. Como parte de los objetivos del laboratorio (*revisar cómo hacer un upgrade y garantizar la compatibilidad entre librerías y versión de Java*), el proyecto se actualizó a **JDK 21 LTS** y **Spring Boot 4.1.2** (commit `b4e35a8`).

---

## Resumen de Cambios de Compatibilidad

| Aspecto | Plantilla original (Java 11 / SB 2.7) | Versión actualizada (Java 21 / SB 4.1.2) | Motivo técnico |
|---|---|---|---|
| **Java / Compilador** | `<java.version>11</java.version>` | `<java.version>21</java.version>` + `<maven.compiler.release>21</maven.compiler.release>` | Soporte LTS moderno y compatibilidad con Spring Framework 7 / Spring Boot 4. |
| **Persistencia (Jakarta EE)** | `javax.persistence.*` y `javax.transaction.Transactional` | `jakarta.persistence.*` y `org.springframework.transaction.annotation.Transactional` | Desde Spring Boot 3+ / Hibernate 6–7 se migró el namespace `javax.*` a `jakarta.*`. |
| **Mapeo de fechas en JPA** | `java.util.Date` con `@Temporal(TemporalType.DATE)` | `java.time.LocalDate` sin `@Temporal` | Hibernate 7 mapea `LocalDate` nativamente a columnas `DATE` sin desfase horario. |
| **Columnas `TEXT` en JPA** | `@Lob` sobre `String` | `@Column(columnDefinition = "TEXT")` en `ProfesionEntity.des` | Evita que Hibernate trate columnas `TEXT` de MariaDB como `CLOB`. |
| **Starter Web** | `spring-boot-starter-web` | `spring-boot-starter-webmvc` | Cambio de nomenclatura de starters en Spring Boot 4. |
| **Swagger / OpenAPI 3** | `springdoc-openapi-ui` 1.x | `springdoc-openapi-starter-webmvc-ui` `3.1.1` | Única línea de `springdoc` compatible con Spring Boot 4 / Spring Framework 7. |
| **Propiedades de MongoDB** | `spring.data.mongodb.*` | `spring.mongodb.*` | Spring Boot 4 renombró el prefijo de configuración de MongoDB; el prefijo antiguo se ignora. |
| **Gestión de versiones (BOM)** | Versiones dispersas en submódulos | `spring-boot-dependencies` (`4.1.2`) en `<dependencyManagement>` del `pom.xml` raíz | Evita conflictos transitivos entre Spring Data, Hibernate, Jackson, SLF4J y Tomcat. |
| **Lombok y `-parameters`** | Dependencia simple sin procesador explícito | `lombok` `1.18.48` declarado en `<annotationProcessorPaths>` + `<parameters>true</parameters>` | Requerido en JDK modernos para procesar `@Data`/`@Slf4j` y para que Spring resuelva nombres de `@PathVariable` y `@Qualifier` sin repetirlos. |
| **Empaquetado ejecutable** | Sin `repackage` configurado correctamente | `spring-boot-maven-plugin` con `mainClass` y `<goal>repackage</goal>` en `rest-input-adapter` y `cli-input-adapter` | Genera los JAR ejecutables (`fat JAR`) listos para `java -jar` y contenedores Docker. |
| **Imagen de MongoDB en Docker** | `mongo:latest` / `8.x` | `mongo:7.0` | MongoDB 8.x falla al arrancar en kernels Linux 6.19–7.0.13 (runners modernos de GitHub Actions) por incompatibilidad de TCMalloc (`SERVER-121912`). |

---

## Lecciones clave para el upgrade en proyectos multimódulo

1. **Centralizar el BOM en el `pom.xml` padre** impide que un módulo (`maria-output-adapter`) importe una versión distinta de Spring o Jackson que otro (`rest-input-adapter`).
2. **Compilar en orden topológico** (`common` -> `domain` -> `application` -> adaptadores de salida -> adaptadores de entrada) y usar `flatten-maven-plugin` con `resolveCiFriendliesOnly` permite mantener una única propiedad `<revision>1.0.0</revision>`.
3. **Probar cada adaptador contra motores reales** tras el upgrade: gracias a la batería de integración se detectó a tiempo el cambio de prefijo `spring.mongodb.*` y el manejo de `LocalDate` en UTC.
