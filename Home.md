¡Bienvenido a la wiki oficial del proyecto hogarLink! 

Aquí encontrarás toda la información necesaria para comprender, contribuir y usar este sistema de alquiler de viviendas.

# Descripción del Proyecto
El objetivo de este proyecto es desarrollar un sistema similar al de Airbnb donde personas particulares pueden reservar alojamientos de propietarios particulares. Esta página proporciona herramientas para dar de alta propiedades, alquilar viviendas, reservarlas. Está diseñada con tecnologías innovadoras como Spring Boot, Thymeleaf y SQLite

## Características Principales
Tipo de aplicación: Plataforma web orientada a la gestión de alquileres y reservas de inmuebles.

Arquitectura: Basada en una arquitectura en 3 capas (presentación, negocio y persistencia), con una estructura modular que facilita el mantenimiento y la evolución del sistema.

Gestión de datos: Uso de DAO (Data Access Objects) para las operaciones CRUD de las entidades principales (usuarios, inmuebles, reservas, pagos).

Base de datos: Persistencia gestionada mediante derbi.

Seguridad: Autenticación segura de usuarios y cifrado de información sensible (contraseñas y datos de pago).

Metodología de desarrollo: Proyecto desarrollado de forma ágil (iterativa e incremental), organizado en sprints y gestionado con GitHub Projects.

Colaboración y control: Soporte a las 3C del desarrollo (Comunicación, Control y Colaboración) mediante herramientas como GitHub y Office 365.

Calidad del software: Cumplimiento de las características de calidad de ISO 25012 (quality by design), priorizando la fiabilidad, usabilidad y mantenibilidad.

Usabilidad: Interfaz intuitiva y sencilla, permitiendo realizar una reserva en un máximo de tres pasos.

Pruebas y validación: Realización de pruebas para validar el el software del proyecto.

Mantenibilidad y configuración: Uso de gestión de configuración del software para mantenimiento correctivo, adaptativo y evolutivo.

Portabilidad: Capacidad de ejecución en distintos sistemas operativos compatibles con el entorno de ejecución y la base de datos

### Tecnologías usadas
En este proyecto estamos utilizando:

Eclipse: Para el desarrollo de código, dependencias... De nuestra aplicación.

Github: Para la estructuración del proyecto, así también para el seguimiento de nuestro trabajo y el poder acceder a la documentación del mismo.

Maven: Se encarga de compilar el código, gestionar dependencias (librerías externas) y automatizar tareas como ejecutar pruebas o generar informes.

SonarCloud: Evalúa el proyecto en busca de errores, vulnerabilidades, código duplicado y problemas de mantenimiento, mostrando métricas e informes para mejorar la calidad del software.

Spring JPA: Permite realizar operaciones CRUD sin escribir SQL manualmente.

JUnit: Framework de pruebas unitarias para Java. Se usa para comprobar que cada parte del código funciona correctamente de forma independiente.

Surefire: Plugin de Maven que ejecuta automáticamente las pruebas JUnit (u otros frameworks) durante la fase de construcción del proyecto y genera informes de resultados.

PMD: Detecta código mal estructurado o malas prácticas (por ejemplo, variables sin usar).

SpotBugs: Encuentra posibles errores lógicos o de seguridad en el código compilado (como null pointer, fugas de recursos, etc.).

SqLite: Base de datos relacional ligera y embebida. La cual vamos a utilizar finalmente para nuestro proyecto HogarLink para gestionar los datos

### Licencia