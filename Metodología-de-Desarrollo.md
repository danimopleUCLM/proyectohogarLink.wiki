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

## Control de versiones (Continuación)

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

**Versión 2.0.0 — Entrega Final**

**v2.0.0 — Puesta en Producción (21 Dec)**

* Acción: Despliegue de la versión definitiva.
* Detalles: Empaquetado final y verificación de todas las funcionalidades integradas.
* Impacto: Proyecto listo para entrega y evaluación.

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
| **0.6.0** | 23 Oct | Migración y configuración SQLite | Cambio de base de datos |
| **0.6.1** | 23 Oct | Modificación de '.gitignore' | Mantenimiento del repositorio |
| **1.0.0** | 26 Oct | Puesta en producción (fase 1) | Hito intermedio |
| **1.1.0** | 24 Nov | Entidades y Tablas BD | Modelo de datos completo |
| **1.1.1** | 24 Nov | Implementación DAOs | Capa de persistencia |
| **1.2.0** | 28 Nov | Controllers REST/MVC | Lógica del servidor |
| **1.2.1** | 1 Dec | Vistas HTML + Login | Integración Front-Back |
| **1.3.0** | 3 Dec | Reservas y Solicitudes | Funcionalidad Core completa |
| **1.3.1** | 9 Dec | UI Final + Lista Deseos | Finalización Frontend |
| **1.4.0** | 14 Dec | Tests JUnit y Cobertura | QA y Testing |
| **1.4.1** | 15 Dec | Informes Surefire | Documentación de pruebas |
| **1.5.0** | 18 Dec | Refactorización y Hotfixes | Código limpio |
| **2.0.0** | 21 Dec | **Puesta en producción final** | **Entrega del proyecto** |
## Pruebas y validación

Cada semana se realizan pruebas de las nuevas funcionalidades para detectar y corregir errores.

Las pruebas incluyen casos de uso específicos, pruebas unitarias, y pruebas de rendimiento para garantizar que el sistema funcione correctamente y de manera eficiente para cada rol.

Esta metodología ágil permite al equipo adaptarse a cambios y asegurar un progreso continuo en el desarrollo de la plataforma, alcanzando de manera eficiente los objetivos planteados y priorizando las necesidades de los distintos tipos de usuarios.