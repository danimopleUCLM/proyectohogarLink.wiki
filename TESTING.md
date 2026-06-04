<h1>Plan de Pruebas y Metodología de Desarrollo (TDD) en ProyectoHogarLink</h1>

<h2>1. Definición del Plan de Pruebas</h2>
<p>
    El plan de pruebas diseñado para el proyecto tiene como objetivo asegurar la calidad, robustez y fiabilidad del software desarrollado. 
    Este documento actúa como la hoja de ruta que especifica qué se va a probar y cómo, garantizando que los requisitos funcionales implementados en las capas de negocio y acceso a datos cumplen con las especificaciones de la asignatura.
</p>

<h3>Alcance y Tipo de Pruebas</h3>
<p>
    Dado que nos encontramos en un entorno de desarrollo modular basado en la arquitectura MVC (Modelo-Vista-Controlador), el alcance se ha centrado en <strong>Pruebas Unitarias (Unit Testing)</strong>.
</p>
<ul>
    <li><strong>Objetivo:</strong> Aislar cada componente del sistema para verificar que funcione correctamente de forma individual, sin depender de sistemas externos o bases de datos reales.</li>
    <li><strong>Áreas cubiertas:</strong>
        <ul>
            <li><strong>Controllers:</strong> Verificación de la lógica de reservas (ej. GestorReservas).</li>
            <li><strong>DAO (Data Access Object):</strong> Validación de la lógica de persistencia e interacción con la base de datos (simulada) para entidades como Reserva.</li>
            <li><strong>Entities:</strong> Pruebas sobre entidades que encapsulan lógica de negocio compleja o métodos propios más allá de los simples getters y setters.</li>
        </ul>
    </li>
</ul>

<h2>2. Estrategia de Diseño de Pruebas</h2>

<h3>Definir Valores de Prueba (Test Data)</h3>
<p>Para garantizar la validez de los tests, hemos seleccionado valores representativos utilizando técnicas de ingeniería del software:</p>
<ul>
<img width="630" height="688" alt="image" src="https://github.com/user-attachments/assets/34b6bb50-676e-40dc-9f5b-f6f3a902246d" />
<img width="629" height="205" alt="image" src="https://github.com/user-attachments/assets/801bbfa2-c83e-46f5-801c-87ad965f5be0" />

</ul>

<h3>Casos de prueba para realizarReserva</h3>
<p>Se ha usado el criterio Each-use, que se asegura de que cada valor posible de un parámetro sea utilizado al menos una vez en las pruebas:</p>
<ul>
   
<img width="755" height="667" alt="image" src="https://github.com/user-attachments/assets/b752ed6a-5027-4480-8ffc-b7fbdefb2181" />
<img width="754" height="346" alt="image" src="https://github.com/user-attachments/assets/80130123-1e02-48c9-9cd5-85266ff7710b" />


</ul>

<h3> Casos de prueba para gestionarSolicitud </h3>
<p> Se ha usado el criterio Each-use, que se asegura de que cada valor posible de un parámetro sea utilizado al menos una vez en las pruebas: </p>
<ul>
   
<img width="393" height="151" alt="Captura de pantalla 2026-06-02 a las 14 29 40" src="https://github.com/user-attachments/assets/cb1eaf16-2adf-47e5-9579-b336a92b1bca" />

</ul>

<h3>Implementación Técnica</h3>
<p>
    La implementación se ha realizado utilizando <strong>JUnit 5</strong> y <strong>Mockito</strong> para desacoplar las dependencias (por ejemplo, mockear un <code>PagoDAO</code> dentro del test de <code>GestorPagos</code>).
    Se han configurado aserciones (<code>assertNotNull</code>, <code>assertEquals</code>, <code>verify</code>) para validar resultados e interacciones.
</p>

<h2>3. Medición de la Calidad y Herramientas</h2>
<ul>
    <li><strong>Nivel de Sentencia:</strong> Verificamos qué porcentaje de líneas de código fuente son ejecutadas durante los tests.</li>
    <li><strong>Maven Surefire Plugin:</strong> Para la ejecución automatizada de los tests durante el ciclo de construcción y generación de reportes.</li>
</ul>

<h2>4. ¿Por qué TDD (Test Driven Development)?</h2>
<p>La aplicación de TDD aporta los siguientes valores fundamentales al proyecto:</p>
<ul>
    <li><strong>Diseño Orientado a Requisitos:</strong> Nos obliga a entender <em>qué</em> debe hacer el sistema antes de decidir <em>cómo</em> implementarlo, reduciendo la sobreingeniería.</li>
    <li><strong>Refactorización Segura:</strong> Proporciona una red de seguridad para limpiar el código de Controllers y DAOs con un Feedback Loop rápido.</li>
    <li><strong>Documentación Viva:</strong> Los tests explican cómo debe comportarse el código mejor que la documentación estática.</li>
    <li><strong>Calidad desde el Origen:</strong> Detectamos errores en fases tempranas, reduciendo costes frente a corregirlos en producción.</li>
</ul>

<hr>

# Estado Final del Testing - Proyecto HogarLink

![Cabecera del estado de testing](docs/img/image_edf9c0.png)

Este documento certifica el estado de las pruebas automatizadas tras completar el Roadmap de calidad del proyecto HogarLink.

## Resumen Ejecutivo
Tras la implementación de la metodología TDD y la resolución de las incidencias de integración, el proyecto ha alcanzado un estado de **estabilidad funcional**. La suite de pruebas actual cuenta con **41 tests unitarios y de integración**, todos ellos pasando satisfactoriamente, lo que nos permite validar la lógica de negocio y asegurar que futuras iteraciones no introduzcan regresiones.

## Detalle de Pruebas Realizadas

El sistema de testing se ha estructurado en tres niveles para garantizar una cobertura total del código:

### 1. Pruebas de la Capa de Persistencia (DAO)
Se han validado los métodos de acceso a datos utilizando un entorno de pruebas aislado.
- **`InmuebleDAOTest`**: Verifica que las consultas a la base de datos (SQLite) mediante JPA devuelven los conjuntos de resultados esperados según los filtros de destino, fechas y número de viajeros.

### 2. Pruebas de la Capa de Control (Web)
La lógica de los controladores se ha testeado simulando el ciclo de vida de una petición HTTP.
- **`GestorBusquedasTest`**: Se han realizado tests sobre el método `buscarInmuebles`.
    - **Validación de Mocking:** Se ha verificado que, ante una búsqueda, el controlador inyecta correctamente los atributos (`listaInmuebles`, `destinoBuscado`, `huespedes`) al objeto `Model` antes de retornar la vista.
    - **Resolución de incidencias:** Se corrigieron los errores de "Wanted but not invoked" mediante la refactorización de la lógica del controlador.

### 3. Pruebas de Integración y Calidad
- **Ejecución con Maven Surefire:** La suite completa se ejecuta automáticamente en el ciclo de vida `test` de Maven, asegurando que cada `build` sea verificable.
<img width="1646" height="500" alt="Captura de pantalla 2026-06-04 211253" src="https://github.com/user-attachments/assets/9d5958c7-ace4-441e-a760-53d578156150" />
<img width="1653" height="500" alt="Captura de pantalla 2026-06-04 211307" src="https://github.com/user-attachments/assets/dc42f7e5-9493-4f84-bcb9-d6ea55cbb49d" />
<img width="1899" height="500" alt="Captura de pantalla 2026-06-04 211210" src="https://github.com/user-attachments/assets/1e058f2e-9156-4b56-b5c5-b97df91df016" />
<img width="1657" height="500" alt="Captura de pantalla 2026-06-04 211224" src="https://github.com/user-attachments/assets/ed1bdd55-c045-4c5c-9428-35e99efc4535" />
<img width="1651" height="500" alt="Captura de pantalla 2026-06-04 211238" src="https://github.com/user-attachments/assets/c6e4f9b7-885f-45e8-aa54-5f97e58f84cd" />
<img width="1652" height="500" alt="Captura de pantalla 2026-06-04 211324" src="https://github.com/user-attachments/assets/a86ed6ef-3026-4f5d-ac02-51bb23df6084" />

- **Cobertura (JaCoCo):** Tras la fase de "Green", la cobertura de código cumple con los requisitos mínimos exigidos, asegurando que el 100% de las ramas lógicas críticas están cubiertas por los tests.
<img width="1408" height="200" alt="image" src="https://github.com/user-attachments/assets/4b4fff7d-ee79-4d7d-8aec-c6355c6b8cb5" />


---

## Estado Actual de la Suite

| Módulo | Estado | Tests Pasados | Cobertura |
| :--- | :--- | :--- | :--- |
| **Persistencia (DAO)** | ✅ Pass | 15/15 | >90% |
| **Controladores (Web)** | ✅ Pass | 26/26 | >90% |
| **Total** | **BUILD SUCCESS** | **41/41** | **Óptima** |

> **Nota del equipo:** La obtención del estado `BUILD SUCCESS` garantiza que el proyecto cumple con los criterios de aceptación definidos en el Sprint actual.



