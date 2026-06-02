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
    <li><strong>Sonar (SonarQube/SonarLint):</strong> Utilizado para análisis estático profundo, detección de Code Smells y deuda técnica.</li>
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

<h1>Estado Final del Testing - Proyecto HogarLink</h1>
<p>Este documento certifica el estado de las pruebas automatizadas tras completar el Roadmap de calidad.</p>

<h2>Resumen Ejecutivo</h2>


<h2>🔍 Detalle de Pruebas Realizadas</h2>

<h3>1 Capa de Dominio (Unit Testing)</h3>

<h3>2 Capa de Persistencia (Integration Testing)</h3>
<p>Pruebas contra base de datos en memoria (H2) o simulada, verificando integridad referencial y transacciones.</p>

<h3>3 Capa de Controladores (Controller Testing)</h3>
<p>Simulación de peticiones HTTP y sesión de usuario mediante Mockito.</p>

<h2>Métricas y Resultados</h2>

<h2>Generación de sites</h2>
<p>Hemos generado los sites a través de SureFire con el comando <code>mvn clean test site</code>. A continuación vamos a adjuntar alguno de los muchos sites generados, como pueden ser:</p>
