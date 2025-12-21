## Metodología de desarrollo

Para el desarrollo de esta aplicación web, se utiliza la metodología ágil, Scrum, que permite dividir el trabajo en iteraciones y adaptar el proyecto según los avances y retroalimentación obtenida en cada ciclo. La estructura principal de la metodología en este proyecto es la siguiente:

## Sprints Semanales
El proyecto se organiza en ciclos cortos de una semana o dos (sprints) dependiendo de la acción a realizar . Cada sprint tiene objetivos claros y específicos, como la implementación de funcionalidades clave o la mejora de características existentes.

Al inicio de cada sprint, el equipo revisa los objetivos de la semana y establece tareas a cumplir en función de las prioridades del proyecto.

## Roles
Como estamos desarrollando una metodología Scrum, distinguimos los siguientes roles:

* **Product Owner**: es el principal responsable del producto, se encarga de definir las características del producto, fijar las fechas de publicación y sus contenidos, asegurar el retorno de la Inversión (ROI), priorizar las características de acuerdo con el valor del mercado, entre otras.

* **Scrum Master**: representa la gestión del proyecto, es responsable de mantener y asegurar los valores del Scrum y sus prácticas, es un facilitador, asegura que el equipo permanezca funcional y productivo...

* **Equipo de desarrollo**: estos son autogestionados, multifuncionales, no distribuidos y tienen un tamaño óptimo, deben trabajar al tiempo completo

## Tareas por rol
**Clientes**: Se da prioridad al desarrollo de funcionalidades relacionadas con el flujo de reservas, selección de viviendas y detalles de reservas.

**Viviendas**: Se planifica la interfaz de gestión del "menú" de la vivienda, permitiendo que los administradores actualicen precios y disponibilidad en tiempo real.

**Administradores**: Se implementan funcionalidades de notificación, registro de reserva y cancelación de la misma, así como la recopilación de datos.

## Control de versiones
**Versión 0.0.x - Inicialización del proyecto**

**v0.0.0 — Subida del proyecto** (24 Sept)

* Acción: Importación inicial del proyecto desde Eclipse.
* Detalles: Configuración base del entorno y estructura del repositorio.
* Impacto: Primer commit funcional.

**v0.0.1 — .gitignore (24 Sept)**

* Acción: Creación del archivo .gitignore.
* Detalles: Exclusión de archivos del sistema operativo y logs.
* Impacto: Sin cambios en el código ni funcionalidad.

**v0.0.2 — Plan de desarrollo (README inicial) (24 Sept)**

* Acción: Documentación inicial del proyecto.
* Detalles: Planificación, estructura y primeros sprints.
* Impacto: Solo documental.

**Versión 1.1.x — Primera Funcionalidad Web**

**v0.1.0 — WebController + inicio.html (29 Sept)**

* Acción: Creación del primer controlador y vista.
> Archivos añadidos:
1. WebController.java
1. inicio.html

* Impacto: Primera funcionalidad accesible desde el navegador.

**Versión 0.2.x — Formularios y Rutas Dinámicas**

**v0.2.0 — Greeting.java, greeting.html y result.html (29 Sept)**

* Acción: Incorporación de entidad, controladores y vistas para /greeting.
> Archivos añadidos:
1. Greeting.java
1. greeting.html
1. result.html

* Impacto: Se añaden formularios y rutas dinámicas con @GetMapping y @PostMapping.

**v0.2.1 — Actualización de README (29 Sept)**

* Acción: Ampliación de la documentación (timeline de desarrollo).
* Impacto: Solo documental; sin cambios en el código.

**Versión 0.3.x — Integración con MongoDB**

**v0.3.0 — Integración de dependencias MongoDB (1 Oct)**

* Acción: Añadida dependencia spring-boot-starter-data-mongodb.
* Configuración: Parámetros iniciales en application.properties.
* Impacto: Preparación para MongoDB, sin alterar la ejecución actual.

**v0.3.1 — Merge con feature/inicio-sesion (1 Oct)**

* Acción: Fusión de ramas y pequeños ajustes en vistas y entidad Greeting.
> Archivos modificados:
1. greeting.java
1. greeting.html
1. result.html

* Impacto: Integración estable; sin romper compatibilidad.

**Versión 0.4.x — CRUD con Usuarios (MongoDB Atlas)**

**v0.4.0 — Formulario User + conexión MongoDB local (2 Oct)**

> Archivos añadidos:
1. User.java
1. UserRepository.java

* Controladores: Nuevas rutas /users en WebController.java.
* Impacto: CRUD parcial funcional.
* Descripción: Permite insertar y listar usuarios desde MongoDB local.

**v0.4.1 — Configuración MongoDB Atlas (2 Oct)**

* Acción: Preparación del entorno para conexión con base de datos en la nube.
* Impacto: No modifica la lógica del programa.

**v0.4.2 — Conexión remota a MongoDB Atlas (2 Oct)**

* Acción: Actualización de application.properties con credenciales de prueba.
* Impacto: Cambio de entorno de ejecución, sin modificaciones estructurales.

**Versión 0.5.x — Pruebas de Conexión y Migración a SQLite**

**v0.5.0 — Formulario de prueba y conexión MongoDB (2 Oct)**

* Acción: Implementación de un formulario de prueba para conectarse a la base de datos de prueba.

* Cambios principales:
1. Creación de la entidad User y la interfaz UserRepository.
1. Actualización de WebController para manejar los formularios Greeting y User.
1. Nuevo formulario User en greeting.html para insertar y listar usuarios.
1. Prueba de conexión con MongoDB local (spring.data.mongodb.uri=mongodb://localhost:27017/prueba).

* Impacto: Se verifica la conexión entre Spring Boot y MongoDB, permitiendo almacenar y listar usuarios.

**v0.5.1 — Actualización del README con sprints (14 Oct)**

* Acción: Se amplía el README.md con información de planificación, versiones y tareas por sprint.
* Impacto: Solo documental; sin cambios en el código.

**v0.6.0 — Configuración y migración a SQLite (22–23 Oct)**

* Acción: Configuración de la base de datos SQLite y adaptación del modelo de datos.

* Cambios realizados:
1. Creación de GreetingDAO.java (interfaz JpaRepository).
1. Actualización de Greeting.java y User.java con anotaciones @Entity, @Id, @GeneratedValue.
1. Verificación de persistencia y funcionamiento con SQLite.
1. Impacto: Migración completa desde MongoDB a SQLite, manteniendo la funcionalidad de inserción y listado.

**v0.6.1 — Modificación del .gitignore para ignorar bases de datos (23 Oct)**

* Acción: Se actualiza el archivo `.gitignore` para excluir archivos de base de datos del control de versiones.  
* Detalles: Se añaden reglas específicas para ignorar ficheros `.db`, `.sqlite` y otros relacionados.  
* Impacto: Mejora del mantenimiento del repositorio, evitando subir archivos locales innecesarios o sensibles.


**Tabla resumen**
| Versión | Fecha | Descripción breve | Impacto |
|:--------:|:------:|:------------------|:--------|
| **0.0.0** | 24 Sept | Subida inicial desde Eclipse | Base del proyecto |
| **0.0.1** | 24 Sept | .gitignore | Configuración del repo |
| **0.0.2** | 24 Sept | README inicial | Documentación |
| **0.1.0** | 29 Sept | WebController + inicio.html | Primera vista funcional |
| **0.2.0** | 29 Sept | Entidad Greeting + rutas `/greeting` | Formularios y resultados |
| **0.3.0** | 1 Oct | Integración MongoDB | Dependencias nuevas |
| **0.4.0** | 2 Oct | CRUD parcial con User | Nueva funcionalidad |
| **0.4.2** | 2 Oct | Conexión MongoDB Atlas | Ejecución en la nube |
| **0.5.0** | 2 Oct | Formulario de prueba + conexión MongoDB | Integración inicial de datos |
| **0.5.1** | 14 Oct | Actualización README (sprints) | Documentación |
| **0.6.0** | 22–23 Oct | Migración y configuración SQLite | Cambio de base de datos |
| **0.6.1** | 23 Oct | Modificación de '.gitignore' para ignorar bases de datos | Mantenimiento del repositorio |
| **1.0.0** | 26 Oct | Puesta en producción del proyecto | - |

## Pruebas y validación

Cada semana se realizan pruebas de las nuevas funcionalidades para detectar y corregir errores.

Las pruebas incluyen casos de uso específicos, pruebas unitarias, y pruebas de rendimiento para garantizar que el sistema funcione correctamente y de manera eficiente para cada rol.

Esta metodología ágil permite al equipo adaptarse a cambios y asegurar un progreso continuo en el desarrollo de la plataforma, alcanzando de manera eficiente los objetivos planteados y priorizando las necesidades de los distintos tipos de usuarios.