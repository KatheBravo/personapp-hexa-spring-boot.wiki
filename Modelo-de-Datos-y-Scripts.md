# Modelo de Datos y Scripts DDL/DML

## Modelo Entidad–Relación (MariaDB)

El sistema modela 4 entidades en la base de datos `persona_db`:

| Tabla | Columnas y tipos | Llaves y restricciones |
|---|---|---|
| `persona` | `cc` `INT(15)`, `nombre` `VARCHAR(45)`, `apellido` `VARCHAR(45)`, `genero` `ENUM('M','F')`, `edad` `INT(3)` NULL | PK: `cc` |
| `profesion` | `id` `INT(6)`, `nom` `VARCHAR(90)`, `des` `TEXT` NULL | PK: `id` |
| `telefono` | `num` `VARCHAR(15)`, `oper` `VARCHAR(45)`, `duenio` `INT(15)` | PK: `num`, FK `telefono_persona_fk` -> `persona(cc)` |
| `estudios` | `id_prof` `INT(6)`, `cc_per` `INT(15)`, `fecha` `DATE` NULL, `univer` `VARCHAR(50)` NULL | PK compuesta: `(id_prof, cc_per)`, FKs -> `persona(cc)` y `profesion(id)` |

---

## Equivalencia Documental en MongoDB

MongoDB no utiliza llaves compuestas ni `JOIN` nativos, por lo que el modelo se adapta así:

| Colección | `_id` | Referencias e índices |
|---|---|---|
| `persona` | `NumberInt` (`cc`) | Campos `telefonos` y `estudios` con `@ReadOnlyProperty` y `@DocumentReference(lazy = true, lookup = ...)` |
| `profesion` | `NumberInt` (`id`) | Campo `estudios` con `@ReadOnlyProperty` y `@DocumentReference(lazy = true, lookup = "{ 'primaryProfesion' : ?#{#self._id} }")` |
| `telefono` | `String` (`num`) | `primaryDuenio` (`@DocumentReference` con el `_id` de `persona`) + índice `telefono_persona_idx` |
| `estudios` | `String` (`cedula-idProfesion`) | `primaryPersona`, `primaryProfesion` + índice único compuesto `estudios_pk_idx` |

### Manejo de fechas en MongoDB (`MongoConfig`)

Spring Data MongoDB convierte `LocalDate` usando la zona horaria del sistema operativo por defecto. Un `ISODate("2015-12-01T00:00:00Z")` en Colombia (`UTC-5`) se leería como `2015-11-30`.
Para evitar este desfase, `MongoConfig` registra `adapter.useNativeDriverJavaTimeCodecs()`, forzando lectura y escritura en UTC.

---

## Scripts en `scripts/`

| Archivo | Propósito |
|---|---|
| `scripts/persona_ddl_maria.sql` | Crea usuario `persona_db`, esquema `persona_db` y las 4 tablas con sus restricciones. |
| `scripts/persona_dml_maria.sql` | Inserta 5 personas, 5 profesiones, 5 teléfonos y 5 estudios de prueba. |
| `scripts/persona_ddl_mongo.js` | Crea usuario `persona_db` en `admin`, colecciones con `$jsonSchema` (`validationAction: "warn"`) e índices. |
| `scripts/persona_dml_mongo.js` | Inserta exactamente los mismos 5 registros por colección con `NumberInt(...)` e `ISODate(...)`. |

> **Nota técnica sobre `mongosh`:** Los scripts `.js` usan `db.getSiblingDB("persona_db")` en lugar de `use persona_db`, porque `mongosh` no acepta comandos interactivos del shell cuando se ejecutan archivos en lote (como al inicializar el contenedor).
