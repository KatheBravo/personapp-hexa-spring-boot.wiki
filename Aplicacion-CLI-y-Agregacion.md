# Aplicación CLI y Manejo de Agregación

El módulo `cli-input-adapter` es una aplicación Spring Boot sin servidor web (`spring.main.web-application-type=none`) que implementa `CommandLineRunner` e inicia `MenuPrincipal`.

---

## Estructura del Menú

1. **Menú Principal (`MenuPrincipal`):**
   - `1` Módulo de Personas (`PersonaMenu`)
   - `2` Módulo de Profesiones (`ProfesionMenu`)
   - `3` Módulo de Teléfonos (`TelefonoMenu`)
   - `4` Módulo de Estudios (`EstudioMenu`)
   - `0` Salir

2. **Selección de Motor en Caliente:**
   Al entrar a cualquier módulo, el usuario elige `1` para **MariaDB** o `2` para **MongoDB**. Cada adaptador CLI instancia los casos de uso correspondientes con los puertos de salida de ese motor, permitiendo cambiar entre MariaDB y MongoDB sin reiniciar la aplicación.

3. **Operaciones CRUD (6 métodos base) en cada módulo:**
   - `1` Ver todo (`findAll`)
   - `2` Buscar (`findOne`)
   - `3` Crear (`create`)
   - `4` Editar (`edit`)
   - `5` Eliminar (`drop`)
   - `6` Contar (`count`)

---

## Manejo de Agregación (Teléfonos y Estudios en Personas)

El requisito de agregación garantiza que ningún teléfono o estudio quede huérfano y que siempre se asocie al usuario correspondiente en el mismo motor de persistencia:

1. **Desde los módulos `TelefonoMenu` y `EstudioMenu`:**
   - Al crear o editar un teléfono, se solicita la **cédula del dueño** (`ccDuenio`), y `PhoneUseCase` valida que esa persona exista en el motor activo antes de persistir.
   - Al crear o editar un estudio, se solicitan la **cédula de la persona** y el **id de la profesión**, validando ambas en `StudyUseCase`.
2. **Directamente desde `PersonaMenu`:**
   - `7` Ver los teléfonos de una persona (`getPhones(cc)`).
   - `8` Ver los estudios de una persona (`getStudies(cc)`).
   - `9` **Agregar un teléfono directamente a una persona:** solicita la cédula, verifica inmediatamente que la persona exista, muestra su nombre y solicita número y operador para asociárselo.
   - `10` **Agregar un estudio directamente a una persona:** solicita la cédula, verifica que la persona exista, y solicita profesión, fecha de grado y universidad.
   - Al buscar una persona (`2`), además de sus datos básicos, se imprimen sus teléfonos y estudios agregados.

> **Manejo de consola (`LectorConsola`):** Toda la lectura usa `scanner.nextLine()` para evitar el bug clásico de mezclar `nextInt()` con `nextLine()`. Los campos opcionales (edad, descripción, fecha, universidad) aceptan `Enter` para quedar en `null`.
