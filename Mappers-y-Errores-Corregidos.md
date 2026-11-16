# Mappers y Errores Corregidos en la Plantilla Base

Durante la lectura y depuración de la plantilla original (`andres-karoll/personapp-hexa-spring-boot`) se identificaron y corrigieron **6 errores críticos** en los mappers y scripts (commit `2b80fbc`):

---

## 1. `EstudiosMapperMaria` y `EstudiosMapperMongo` retornaban `null`

- **Problema:** En la plantilla, `fromAdapterToDomain(...)` en `EstudiosMapperMaria` y `EstudiosMapperMongo` devolvía `null` directamente. Como resultado, cualquier persona o profesión con estudios fallaba o perdía sus registros al mapear la lista `estudios`.
- **Solución:** Se implementó la conversión completa de `EstudiosEntity` / `EstudiosDocument` a `Study`, construyendo `person` y `profession` mediante conversión básica sin listas (`toDomainBasic`), además de normalizar `fecha` (`LocalDate`) y `univer`.

---

## 2. Recursión infinita (`StackOverflowError`) entre mappers

- **Problema:**
  - `PersonaMapperMaria` llamaba a `TelefonoMapperMaria` y `EstudiosMapperMaria` para poblar sus listas.
  - A su vez, `TelefonoMapperMaria` y `EstudiosMapperMaria` volvían a llamar a `PersonaMapperMaria.fromAdapterToDomain(duenio)` (y `ProfesionMapperMaria.fromAdapterToDomain(profesion)`).
  - Esto generaba un ciclo infinito:
    `Persona -> Telefono -> Persona -> Telefono -> ... -> StackOverflowError`
- **Solución:** Se introdujo el método estático `toDomainBasic(...)` en `PersonaMapperMaria`, `ProfesionMapperMaria`, `PersonaMapperMongo` y `ProfesionMapperMongo`, el cual mapea los datos propios de la entidad/documento dejando sus listas (`phoneNumbers`, `studies`) vacías. Los mappers hijos (`TelefonoMapper*` y `EstudiosMapper*`) llaman exclusivamente a `toDomainBasic(...)`.

---

## 3. Dependencias circulares entre beans de Spring

- **Problema:** Debido a la inyección mutua entre `PersonaMapper*`, `TelefonoMapper*`, `ProfesionMapper*` y `EstudiosMapper*`, Spring rechazaba el arranque a menos que se activara `spring.main.allow-circular-references=true`.
- **Solución:** Al usar métodos estáticos `toDomainBasic(...)` en los mappers padres, `TelefonoMapper*` y `EstudiosMapper*` dejaron de inyectar a `PersonaMapper*` y `ProfesionMapper*`. El grafo de dependencias quedó acíclico y se eliminó la propiedad `allow-circular-references`.

---

## 4. `PersonaMapperRest.fromAdapterToDomain` devolvía una persona vacía

- **Problema:** Al recibir un `POST /api/v1/persona`, `PersonaMapperRest.fromAdapterToDomain(PersonaRequest)` retornaba `new Person()` sin copiar los campos del request, guardando registros vacíos o fallando por nulos.
- **Solución:** Se mapearon todos los campos (`dni`, `firstName`, `lastName`, `sex`, `age`) apoyándose en la clase utilitaria `RestValues`, que valida obligatoriedad y formato (enteros, `M`/`F`, fechas `yyyy-MM-dd`) y lanza `InvalidDataException` (traducida a HTTP `400 Bad Request`).

---

## 5. `NullPointerException` al comparar `Character genero`

- **Problema:** Expresiones como `genero == 'F'` con un `Character` potencialmente `null` provocaban autoboxing/unboxing y lanzaban `NullPointerException`.
- **Solución:** Se reemplazó por comparación segura con `Character.valueOf('F').equals(genero)` y `Character.valueOf('M').equals(genero)` (y `"F".equals(genero)` en MongoDB).

---

## 6. Edición en MariaDB sin pérdida de relaciones ni problemas de `cascade`

- **Problema adicional en adaptadores JPA:**
  - Al editar una persona (`PersonOutputAdapterMaria.save`) o profesión (`ProfessionOutputAdapterMaria.save`), crear una entidad nueva vacía y llamar a `save()` sobreescribía o desvinculaba las colecciones `@OneToMany`.
  - Al eliminar un teléfono (`PhoneOutputAdapterMaria.delete`) o estudio (`StudyOutputAdapterMaria.delete`), la relación bidireccional con `CascadeType.ALL` en el padre podía mantener el hijo vivo en memoria si no se removía de la lista del padre.
- **Solución:**
  - En `save()`: se busca primero la entidad administrada existente y se usa `copyToAdapter(...)` para actualizar solo los campos propios sin tocar las listas.
  - En `delete()`: antes de borrar el hijo, se remueve explícitamente de `duenio.getTelefonos()` / `persona.getEstudios()` / `profesion.getEstudios()`.
  - En MongoDB (`PersonOutputAdapterMongo.delete` y `ProfessionOutputAdapterMongo.delete`), al no existir `FOREIGN KEY` ni `ON DELETE CASCADE`, se invoca explícitamente `eliminarPorDuenio`, `eliminarPorPersona` y `eliminarPorProfesion` antes de borrar el documento padre.
