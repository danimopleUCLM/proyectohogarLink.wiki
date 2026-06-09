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

**v0.0.0 — Subida del proyecto (24 Sept)**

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

**Versión 0.1.x — Primera Funcionalidad Web**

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
* Impacto: CRUD parcial funcional. Permite insertar y listar usuarios desde MongoDB local.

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
* Impacto: Se verifica la conexión entre Spring Boot y MongoDB.

**v0.5.1 — Actualización del README con sprints (14 Oct)**

* Acción: Se amplía el README.md con información de planificación, versiones y tareas por sprint.
* Impacto: Solo documental; sin cambios en el código.

**Versión 0.6.x — Migración definitiva a SQL**

**v0.6.0 — Configuración y migración a SQLite (22–23 Oct)**

* Acción: Configuración de la base de datos SQLite y adaptación del modelo de datos.
* Cambios realizados:
1. Creación de GreetingDAO.java (interfaz JpaRepository).
1. Actualización de Greeting.java y User.java con anotaciones @Entity, @Id, @GeneratedValue.
1. Verificación de persistencia y funcionamiento con SQLite.
* Impacto: Migración completa desde MongoDB a SQLite, manteniendo la funcionalidad de inserción y listado.

**v0.6.1 — Modificación del .gitignore para ignorar bases de datos (23 Oct)**

* Acción: Se actualiza el archivo `.gitignore` para excluir archivos de base de datos (`.db`, `.sqlite`).
* Impacto: Mejora del mantenimiento del repositorio.

**Versión 1.0.0 — Primera Puesta en Producción (26 Oct)**

* Acción: Cierre de la primera fase del proyecto y entrega inicial.
* Impacto: Versión estable base para el desarrollo avanzado.

---

**Versión 1.1.x — Estructura de Datos y Persistencia Avanzada**

**v1.1.0 — Definición del Modelo de Datos y Entidades (24 Nov)**

* Acción: Creación del esquema de base de datos y mapeo de objetos (ORM).
* Detalles: Implementación de tablas y entidades JPA para el núcleo del negocio.
> Archivos añadidos:
1. Entidades: Usuario.java, Inquilino.java, Propietario.java
1. Entidades de Negocio: Inmueble.java, Disponibilidad.java, Reserva.java, SolicitudReserva.java
1. Entidades de Soporte: Pago.java, PoliticaCancelacion.java, MetodoPago.java

* Impacto: Base de datos estructurada con relaciones definidas entre usuarios, propiedades y reservas.

**v1.1.1 — Capa de Acceso a Datos (DAO) (24 Nov)**

* Acción: Implementación del patrón DAO y repositorios.
* Detalles: Abstracción de la capa de datos para gestión limpia de la persistencia.
> Archivos añadidos:
1. AbstractEntityDAO.java (Genérico)
1. UserDAO.java, InmuebleDAO.java, DisponibilidadDAO.java
1. ReservaDAO.java, SolicitudDAO.java, PagoDAO.java

* Impacto: Separación de responsabilidades; acceso a datos centralizado.

**Versión 1.2.x — Lógica de Negocio y Controladores**

**v1.2.0 — Controladores y Endpoints (28 Nov)**

* Acción: Creación y corrección de controladores.
* Detalles: Implementación de lógica GET, POST, PUT y DELETE. Corrección de warnings en entidades.
* Impacto: El backend ya es capaz de procesar peticiones del frontend.

**v1.2.1 — Vistas Base e Inicio de Sesión (1 Dec)**

* Acción: Desarrollo del frontend principal y sistema de login.
> Archivos añadidos:
1. login.html
1. lista_inmuebles.html
1. detalle_inmueble.html
1. panel_propietario.html

* Impacto: Interfaz gráfica funcional conectada con los controladores.

**v1.2.2 — Integración y Merges (1 Dec)**

* Acción: Fusión de ramas (development, features, hotfix).
* Detalles: Corrección en la creación de usuarios en el login y gestión manual en abstractDAO.
* Impacto: Unificación del trabajo del equipo y estabilización de ramas.

**Versión 1.3.x — Funcionalidad Core (Reservas y Gestión)**

**v1.3.0 — Gestión de Reservas y Solicitudes (3 Dec)**

* Acción: Finalización del ciclo de alquiler.
* Detalles: Funcionalidad completa de solicitar reserva, aceptar/rechazar y gestión de notificaciones.
* Impacto: El flujo principal de la aplicación (Inquilino -> Reserva -> Propietario) está completo.

**v1.3.1 — Finalización Front y Lista de Deseos (9 Dec)**

* Acción: Pulido visual y funcionalidades extra.
* Detalles: Implementación final de estilos y corrección de la "Lista de Deseos".
* Impacto: Experiencia de usuario finalizada (UX/UI).

**Versión 1.4.x — Calidad y Testing**

**v1.4.0 — Tests Unitarios y de Integración (10–14 Dec)**

* Acción: Implementación de suite de pruebas JUnit.
* Detalles: Tests para Controllers (GestorUsuarios, GestorPagos), DAOs y Entidades con lógica propia.
* Impacto: Aseguramiento de la calidad y robustez del código.

**v1.4.1 — Informes de Pruebas (Surefire) (15 Dec)**

* Acción: Configuración de Maven Surefire Plugin.
* Detalles: Generación de sites y reportes automáticos de test.
> Archivos modificados:
1. pom.xml (configuración surefire)

* Impacto: Documentación técnica de la cobertura de código.

**Versión 1.5.x — Estabilización Final**

**v1.5.0 — Refactorización y Mantenibilidad (18 Dec)**

* Acción: Code Freeze y limpieza.
* Detalles: Solución de "errores de confiabilidad", problemas de mantenibilidad de alto impacto y hotfixes finales.
* Impacto: Código optimizado, limpio y seguro.

**Versión 2.0.0 — Primera Entrega Final**

**v2.0.0 — Puesta en Producción (21 Dec)**

* Acción: Despliegue de la versión inicial entregada.
* Detalles: Empaquetado y verificación de funcionalidades integradas.
* Impacto: Proyecto sometido a evaluación (primera convocatoria).

---

**Versión 2.1.x — Correcciones post-entrega y Altas de Inmuebles**

**v2.1.0 — Alta de propiedades y disponibilidades (10–11 Feb)**

* Acción: Implementación y corrección del flujo para registrar nuevos inmuebles.
* Detalles: Creación de la vista (`form_inmueble.html`) para dar de alta pisos, corrección en la publicación de disponibilidades y resolución de conflictos asociados en la base de datos.
* Impacto: Los propietarios ahora pueden publicar nuevas propiedades y establecer su disponibilidad.

**v2.1.1 — Correcciones en reservas, pagos y validaciones (10–12 Feb)**

* Acción: Corrección de bugs críticos y mejora de validaciones lógicas.
* Detalles: Corrección en persistencia de reservas y errores de integridad en el flujo de pagos. Adición de validación visual (mensaje de error) si un propietario intenta alquilar su propia propiedad.
* Impacto: Mayor robustez en el núcleo de la aplicación.

**Versión 2.2.x — Mejoras de Búsqueda y UX**

**v2.2.0 — Mejoras en el buscador y detalle de direcciones (2 Mar)**

* Acción: Optimización de los filtros de búsqueda y presentación de datos.
* Detalles: Implementación de filtro por fechas y viajeros en el buscador, y desglose más claro de las direcciones.
* Impacto: Mejora significativa en la experiencia de usuario (UX) para los inquilinos.

---

**Versión 2.3.x — Calidad de Software: TDD y Clean Code**

**v2.3.0 — Implementación TDD en GestorReservas (4 Jun)**

* Acción: Aplicación de Test-Driven Development (TDD) para validar la lógica de reservas.
* Detalles: Creación de los 16 Casos de Prueba (CP) en `GestorReservasTest`. Se logró la "Fase Verde" completa seguida de una refactorización de las pruebas.
* Impacto: Cobertura exhaustiva de la lógica de negocio, asegurando que todos los escenarios de reserva responden exactamente como se espera.

**v2.3.1 — Mantenibilidad y Corrección de Code Smells (8 Jun)**

* Acción: Refactorización general enfocada en la calidad del código (Maintainability).
* Detalles: 
    * Renombrado de paquetes para cumplir con las convenciones de Java (de `DAO` a `dao`).
    * Corrección de visibilidad de constructores.
    * Refactorización de métodos estáticos y métodos que devolvían siempre el mismo valor (especialmente en `GestorReservas`).
    * Solución de *issues* restantes marcados por herramientas de análisis estático.
* Impacto: Código más limpio, estandarizado y fácil de mantener a futuro, eliminando deuda técnica.

**Versión 3.0.0 — Entrega Final**

**v3.0.0 — Puesta en Producción Final (9 Jun)**

* Acción: Despliegue de la versión definitiva del proyecto.
* Detalles: Código congelado con todas las funcionalidades core activas, base de datos estable, tests en verde y código refactorizado.
* Impacto: Versión final preparada para la defensa y evaluación.

---

### Tabla resumen de versiones

| Versión | Fecha | Descripción breve | Impacto |
|:--------:|:------:|:------------------|:--------|
| **0.0.0** | 24 Sept | Subida inicial desde Eclipse | Base del proyecto |
| **0.1.0** | 29 Sept | WebController + inicio.html | Primera vista funcional |
| **0.2.0** | 29 Sept | Entidad Greeting + rutas `/greeting` | Formularios y resultados |
| **0.3.0** | 1 Oct | Integración MongoDB | Dependencias nuevas |
| **0.4.0** | 2 Oct | CRUD parcial con User | Nueva funcionalidad |
| **0.4.2** | 2 Oct | Conexión MongoDB Atlas | Ejecución en la nube |
| **0.5.0** | 2 Oct | Formulario prueba + conexión DB | Integración de datos |
| **0.6.0** | 23 Oct | Migración a SQLite | Cambio de base de datos |
| **1.0.0** | 26 Oct | Puesta en producción (Fase 1) | Hito intermedio |
| **1.1.0** | 24 Nov | Entidades y Tablas BD | Modelo de datos completo |
| **1.1.1** | 24 Nov | Implementación DAOs | Capa de persistencia |
| **1.2.0** | 28 Nov | Controllers REST/MVC | Lógica del servidor |
| **1.2.1** | 1 Dec | Vistas HTML + Login | Integración Front-Back |
| **1.3.0** | 3 Dec | Reservas y Solicitudes | Funcionalidad Core completa |
| **1.4.0** | 14 Dec | Tests JUnit y Cobertura | QA y Testing |
| **1.5.0** | 18 Dec | Refactorización y Hotfixes | Código limpio |
| **2.0.0** | 21 Dec | Puesta en producción (1ª Entrega) | Entrega intermedia |
| **2.1.0** | 11 Feb | Alta de inmuebles y disponibilidades | Funcionalidad Propietarios |
| **2.1.1** | 12 Feb | Fix persistencia, pagos y validación | Resolución de Bugs Core |
| **2.2.0** | 2 Mar | Mejora en buscador y direcciones | Optimización UX/Búsqueda |
| **2.3.0** | 4 Jun | Implementación TDD en GestorReservas | Validación de negocio |
| **2.3.1** | 8 Jun | Code Smells y Mantenibilidad | Calidad del código (Clean Code)|
| **3.0.0** | 9 Jun | **Puesta en producción final** | **Entrega definitiva** |
## Pruebas y validación

Cada semana se realizan pruebas de las nuevas funcionalidades para detectar y corregir errores.

Las pruebas incluyen casos de uso específicos, pruebas unitarias, y pruebas de rendimiento para garantizar que el sistema funcione correctamente y de manera eficiente para cada rol.

Esta metodología ágil permite al equipo adaptarse a cambios y asegurar un progreso continuo en el desarrollo de la plataforma, alcanzando de manera eficiente los objetivos planteados y priorizando las necesidades de los distintos tipos de usuarios.