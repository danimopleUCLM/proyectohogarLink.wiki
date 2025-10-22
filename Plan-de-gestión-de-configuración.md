# Necesidades del usuario
Necesidades para la Gestión de la Configuración

La Gestión de la Configuración (GC) es un proceso fundamental para asegurar la integridad, calidad y trazabilidad del proyecto. Este documento describe las necesidades específicas que el sistema de GC debe satisfacer para el equipo de desarrollo y el éxito del proyecto.


**1. Control de Versiones y Colaboración**


El proyecto es desarrollado por un equipo, por lo que es crucial gestionar el trabajo colaborativo de forma eficiente.

Necesidad: Disponer de un repositorio de código centralizado y accesible para todos los miembros del equipo.

Solución: Se utilizará GitHub para almacenar todo el código fuente, la documentación y otros artefactos del proyecto.

Necesidad: Permitir que los desarrolladores trabajen en paralelo en diferentes funcionalidades sin interferir entre sí.

Solución: Se implementará una estrategia de ramificación (branching), como Git Flow, que permita el desarrollo de nuevas características y la corrección de errores de forma aislada antes de integrarlas en la línea principal de desarrollo (develop).

Necesidad: Prevenir la pérdida de trabajo y gestionar los conflictos al integrar cambios de diferentes desarrolladores.

Solución: Se utilizarán los mecanismos de pull request y merge de GitHub para revisar e integrar los cambios de forma controlada.

**2. Gestión del Cambio**

A medida que el proyecto evolucione, surgirán nuevas ideas, requisitos y errores que deberán ser gestionados formalmente.

Necesidad: Contar con un proceso formal para solicitar, evaluar, aprobar, implementar y verificar cambios en cualquier elemento del proyecto (código, requisitos, etc.).

Solución: Se utilizará GitHub Issues para registrar y dar seguimiento a todas las peticiones de cambio (Change Requests), asegurando que cada una sea analizada por el equipo antes de su implementación.

**3. Trazabilidad**

Es vital poder rastrear la vida de un requisito desde su concepción hasta su implementación y prueba.

Necesidad: Vincular los requisitos funcionales y no funcionales con los componentes de software, pruebas y documentación correspondientes.

Solución: Los commits en Git deberán hacer referencia al ID de la issue o tarea correspondiente en GitHub Projects. Esto permitirá trazar qué cambio de código implementa qué requisito o corrige qué error.

**4. Automatización de la Construcción e Integración**

El proceso de compilar, probar y empaquetar la aplicación debe ser fiable y repetible.

Necesidad: Automatizar el proceso de construcción del sistema para garantizar la consistencia.

Solución: Se utilizará Maven para gestionar las dependencias, compilar el código fuente, ejecutar las pruebas unitarias (JUnit) y generar el artefacto desplegable de la aplicación Spring Boot.

Necesidad: Asegurar la calidad del código de forma continua.

Solución: El proceso de construcción se integrará con herramientas de análisis estático de código como SonarCloud, PMD y SpotBugs para detectar errores, vulnerabilidades y malas prácticas de forma temprana.

**5. Gestión de Entregas (Releases)**

El proyecto generará diferentes versiones del software que deben ser identificadas y gestionadas adecuadamente.

Necesidad: Identificar de forma única cada versión del software entregada para pruebas o para el cliente.

Solución: Se adoptará el estándar de Versionado Semántico (Major.Minor.Patch) para etiquetar las releases en GitHub. Esto aportará claridad sobre la naturaleza de los cambios entre versiones.

Necesidad: Poder recrear cualquier versión anterior del software en cualquier momento.

Solución: Las líneas base (baselines) se definirán mediante etiquetas (tags) en Git, las cuales marcarán un conjunto específico de versiones de todos los componentes que conforman una release.

**6. Auditoría y Reporte**

El equipo y los responsables del proyecto necesitan visibilidad sobre el estado y la evolución del software.

Necesidad: Conocer el estado de la configuración en cualquier momento (ej. qué versiones de los ficheros componen una release).

Solución: Se utilizará el historial de Git y las herramientas de GitHub para generar informes sobre los cambios implementados, el estado de las issues y la evolución de las versiones.

Necesidad: Verificar que los procedimientos de GC se están siguiendo correctamente.

Solución: Se realizarán auditorías periódicas para asegurar que el software construido se corresponde con los elementos versionados en el repositorio y que se sigue el proceso de gestión de cambios.

## Requisitos funcionales
1. Gestión de usuarios:
El sistema debe permitir registrar, modificar y eliminar usuarios (propietarios e inquilinos), además debe validar credenciales de inicio de sesión.

1. Gestión de inmuebles:
El propietario debe poder dar de alta un inmueble con sus datos (dirección, precio, disponibilidad, políticas de cancelación, etc.) y poder modificar o eliminar sus inmuebles registrados.

1. Disponibilidad y reservas:
El sistema debe mostrar la disponibilidad de los inmuebles. El inquilino debe poder realizar solicitudes de reserva. El sistema debe permitir confirmar o rechazar una reserva.

1. Pagos:
El sistema debe permitir al inquilino realizar pagos a través de métodos disponibles (transferencia, tarjeta de crédito, débito, PayPal) y generar y almacenar una referencia de pago única (UUID).

1. Notificaciones:
El sistema debe enviar notificaciones de confirmación y cancelación (si la hubiera) de reserva al inquilino y al propietario.

1. Gestión de reservas:
El sistema debe permitir listar reservas activas y su historial. El sistema debe registrar fecha, estado y método de pago en cada reserva.

## Requisitos no funcionales

1. Seguridad:
El sistema debe garantizar la autenticación de usuarios mediante credenciales seguras, ademas dicha información "sensible" (ej. contraseñas, datos de pago) debe almacenarse cifrada.

1. Disponibilidad y fiabilidad:
El sistema debe estar disponible al menos el 99% del tiempo para consultas y reservas. Por otra parte debe garantizar que una reserva no pueda ser confirmada dos veces para el mismo inmueble y fechas (consistencia de datos).

1. Escalabilidad:
El sistema debe soportar un número creciente de usuarios concurrentes sin degradar significativamente el rendimiento.

1. Usabilidad:
La interfaz debe ser clara e intuitiva, permitiendo al usuario realizar reservas en un máximo de 3 pasos.

1. Mantenibilidad:
La arquitectura en capas (presentación, negocio, dominio, persistencia) debe permitir modificar una capa sin afectar directamente las demás.

1. Portabilidad:
El sistema debe poder ejecutarse en distintos sistemas operativos siempre que tengan soporte para la base de datos y el entorno de ejecución.

### Mantenimiento del plan
Mantenimiento del Plan de Gestión de la Configuración

Este documento establece el procedimiento para la revisión, actualización y comunicación de los cambios en el Plan de Gestión de la Configuración (PGC) a lo largo del ciclo de vida del proyecto. El objetivo es garantizar que el plan se mantenga relevante, eficaz y alineado con las necesidades cambiantes del proyecto.

**1. Responsabilidades**

Responsable del Plan: El Jefe de Proyecto será el responsable final de mantener la integridad y actualidad del Plan de Gestión de la Configuración.

Propuesta de Cambios: Cualquier miembro del equipo de desarrollo puede y debe proponer modificaciones al PGC si identifica oportunidades de mejora, ineficiencias en los procesos actuales o desviaciones respecto a lo planificado.

**2. Frecuencia de Revisión**

El PGC es un documento vivo y debe adaptarse a la evolución del proyecto. Por ello, se establecen los siguientes puntos de revisión:

Revisión Periódica: El plan se revisará formalmente al inicio de cada sprint. Esto asegura que los procesos de configuración se ajustan a los objetivos y tareas del sprint actual.

Revisión por Eventos: Se realizará una revisión extraordinaria del plan siempre que ocurra un cambio significativo que afecte a los procesos de desarrollo, como por ejemplo:

La incorporación de una nueva herramienta clave en el flujo de trabajo.

Un cambio sustancial en la arquitectura del software.

Una modificación en la estructura o roles del equipo de desarrollo.

La finalización de un hito importante del proyecto.

**3. Proceso de Modificación del Plan**

Para garantizar que los cambios en el PGC se realicen de forma controlada y transparente, se seguirá el siguiente proceso:

Propuesta del Cambio:

La persona que identifique la necesidad de un cambio deberá crear una nueva "Issue" en el repositorio de GitHub del proyecto, utilizando una etiqueta específica como mejora-proceso o plan-gc.

En la issue se deberá describir claramente el cambio propuesto y justificar los motivos y beneficios esperados.

Evaluación:

El Jefe de Proyecto analizará la propuesta, evaluando su impacto en el cronograma, los recursos, las herramientas y el flujo de trabajo del equipo.

Si es necesario, se discutirá la propuesta en la reunión de planificación del siguiente sprint con todo el equipo para recoger diferentes puntos de vista.

Aprobación:

Los cambios al plan serán aprobados por el Jefe de Proyecto. La aprobación quedará registrada en la issue correspondiente.

Implementación y Comunicación:

Una vez aprobado, el Jefe de Proyecto actualizará el documento del PGC en el repositorio.

Se creará un nuevo commit con un mensaje descriptivo del cambio realizado, asegurando que el propio plan esté versionado.

Se comunicará la actualización a todo el equipo a través de los canales de comunicación establecidos (por ejemplo, en la reunión diaria o por el chat del equipo), asegurando que todos los miembros conocen y entienden el proceso actualizado.
