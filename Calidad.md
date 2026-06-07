## Metodología utilizada 
Para asegurar la calidad del software, hemos implementado un ciclo de vida basado en **TDD (Test-Driven Development)** y **Análisis Estático**. El flujo de trabajo ha consistido en:
- **Desarrollo:** Uso de Java 21/23 y Spring Boot 3.5.6.
- **Testing:** Suite de pruebas unitarias con JUnit 5 y Mockito, enfocada en validar los controladores (`GestorBusquedasTest`) y la capa de persistencia (`InmuebleDAOTest`).
- **QA:** Integración de **JaCoCo** para métricas de cobertura y **SonarQube** para análisis de deuda técnica.
- **Integración:** Uso de Git con gestión de ramas para asegurar la integridad durante la resolución de incidencias.



## Resumen
El proyecto HogarLink ha pasado por un proceso de estabilización crítica. Partiendo de una fase donde existían discrepancias entre las expectativas de los tests (Fase Roja) y la implementación real, logramos converger mediante la refactorización y la integración continua. El hito final se alcanzó al resolver los conflictos de fusión en Git y corregir la inyección de dependencias, obteniendo un estado de `BUILD SUCCESS` que garantiza la estabilidad del sistema.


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


## Tipos de errores

### Errores de consistencia 
- **Descripción:** Fallos durante la ejecución de tests de integración contra la base de datos (SQLite). Se producían conflictos en la creación de esquemas (`Table already exists`) debido a una configuración persistente en el contexto de Spring.
- **Acción:** Ajuste de la configuración de Hibernate y JPA para garantizar que el esquema se gestione correctamente según el ciclo de vida del test, evitando errores de duplicidad en `Greeting` y `Inmueble`.

### Errores de intencionalidad
- **Descripción:** Fallos reportados por Mockito durante la ejecución de `GestorBusquedasTest`. El error `Wanted but not invoked: model.addAttribute("destinoBuscado", "Madrid")` indicaba que el controlador no estaba inyectando correctamente los atributos de búsqueda al modelo antes de renderizar la vista.
<img width="886" height="377" alt="image" src="https://github.com/user-attachments/assets/e0768414-fa62-4524-b233-18740de33c9a" />
- **Acción:** Refactorización del controlador `GestorBusquedas.java`. Se añadieron las instrucciones `model.addAttribute(...)` necesarias para satisfacer las expectativas del contrato definido en el test, garantizando la correcta comunicación entre la capa de control y la vista.

### Errores de adaptabilidad
- **Descripción:** Incompatibilidad de versiones durante la instrumentación de código con JaCoCo. El error `Unsupported class file major version 67` aparecía debido a que el compilador utilizaba Java 23, mientras que el plugin de JaCoCo requería una versión superior para interpretar el bytecode.
- **Acción:** Actualización de la versión del plugin `jacoco-maven-plugin` a la 0.8.13 en el `pom.xml`, asegurando la compatibilidad completa con el entorno de ejecución moderno.

### Errores de responsabilidad
- **Descripción:** Errores humanos en la ejecución de comandos Git (ej. `ccmmit` en lugar de `commit`, `crigin` en lugar de `origin`) y mala gestión de sincronización que provocó conflictos de fusión (`behind by 15 commits`).
- **Acción:** Implementación de un protocolo de "pre-push". Se utilizó `git reflog` para recuperar commits perdidos mediante `git cherry-pick`, y se estandarizó la resolución de conflictos manual para asegurar que los cambios locales y remotos se integraran sin pérdida de lógica.

---
*Estado final del proyecto verificado mediante ejecución exitosa de suite de tests:*
<img width="797" height="131" alt="image" src="https://github.com/user-attachments/assets/9fc98866-62fe-4c4b-b2cc-96eb367f98e2" />
