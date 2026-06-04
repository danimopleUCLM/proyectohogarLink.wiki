# Memoria de Calidad: Proyecto HogarLink

## Metodología utilizada 
Para asegurar la calidad del software, hemos implementado un ciclo de vida basado en **TDD (Test-Driven Development)** y **Análisis Estático**. El flujo de trabajo ha consistido en:
- **Desarrollo:** Uso de Java 21/23 y Spring Boot 3.5.6.
- **Testing:** Suite de pruebas unitarias con JUnit 5 y Mockito, enfocada en validar los controladores (`GestorBusquedasTest`) y la capa de persistencia (`InmuebleDAOTest`).
- **QA:** Integración de **JaCoCo** para métricas de cobertura y **SonarQube** para análisis de deuda técnica.
- **Integración:** Uso de Git con gestión de ramas para asegurar la integridad durante la resolución de incidencias.



## Resumen
El proyecto HogarLink ha pasado por un proceso de estabilización crítica. Partiendo de una fase donde existían discrepancias entre las expectativas de los tests (Fase Roja) y la implementación real, logramos converger mediante la refactorización y la integración continua. El hito final se alcanzó al resolver los conflictos de fusión en Git y corregir la inyección de dependencias, obteniendo un estado de `BUILD SUCCESS` que garantiza la estabilidad del sistema.

## Tipos de errores

### Errores de consistencia 
- **Descripción:** Fallos durante la ejecución de tests de integración contra la base de datos (SQLite). Se producían conflictos en la creación de esquemas (`Table already exists`) debido a una configuración persistente en el contexto de Spring.
- **Acción:** Ajuste de la configuración de Hibernate y JPA para garantizar que el esquema se gestione correctamente según el ciclo de vida del test, evitando errores de duplicidad en `Greeting` y `Inmueble`.

### Errores de intencionalidad
- **Descripción:** Fallos reportados por Mockito durante la ejecución de `GestorBusquedasTest`. El error `Wanted but not invoked: model.addAttribute("destinoBuscado", "Madrid")` indicaba que el controlador no estaba inyectando correctamente los atributos de búsqueda al modelo antes de renderizar la vista.
![Error Mockito Wanted but not invoked](docs/img/image_ee8848.png)
- **Acción:** Refactorización del controlador `GestorBusquedas.java`. Se añadieron las instrucciones `model.addAttribute(...)` necesarias para satisfacer las expectativas del contrato definido en el test, garantizando la correcta comunicación entre la capa de control y la vista.

### Errores de adaptabilidad
- **Descripción:** Incompatibilidad de versiones durante la instrumentación de código con JaCoCo. El error `Unsupported class file major version 67` aparecía debido a que el compilador utilizaba Java 23, mientras que el plugin de JaCoCo requería una versión superior para interpretar el bytecode.
![Error de instrumentación Java/JaCoCo](docs/img/image_eee9bd.png)
- **Acción:** Actualización de la versión del plugin `jacoco-maven-plugin` a la 0.8.13 en el `pom.xml`, asegurando la compatibilidad completa con el entorno de ejecución moderno.

### Errores de responsabilidad
- **Descripción:** Errores humanos en la ejecución de comandos Git (ej. `ccmmit` en lugar de `commit`, `crigin` en lugar de `origin`) y mala gestión de sincronización que provocó conflictos de fusión (`behind by 15 commits`).
![Error sintáctico en Git](docs/img/image_eeff8a.png)
![Error de push en Git](docs/img/image_eefbcf.png)
- **Acción:** Implementación de un protocolo de "pre-push". Se utilizó `git reflog` para recuperar commits perdidos mediante `git cherry-pick`, y se estandarizó la resolución de conflictos manual para asegurar que los cambios locales y remotos se integraran sin pérdida de lógica.

---
*Estado final del proyecto verificado mediante ejecución exitosa de suite de tests:*
![Build Success final](docs/img/image_ee7d21.png)