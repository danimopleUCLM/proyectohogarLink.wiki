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
            <li><strong>Controllers:</strong> Verificación de la lógica de recepción de peticiones y orquestación de servicios (ej. GestorPagos).</li>
            <li><strong>DAO (Data Access Object):</strong> Validación de la lógica de persistencia e interacción con la base de datos (simulada) para entidades como Reserva o Disponibilidad.</li>
            <li><strong>Entities:</strong> Pruebas sobre entidades que encapsulan lógica de negocio compleja o métodos propios más allá de los simples getters y setters.</li>
        </ul>
    </li>
</ul>

<h2>2. Estrategia de Diseño de Pruebas</h2>

<h3>Definir Valores de Prueba (Test Data)</h3>
<p>Para garantizar la validez de los tests, hemos seleccionado valores representativos utilizando técnicas de ingeniería del software:</p>
<ul>
    <li><strong>Partición de Equivalencia:</strong> Selección de datos válidos (flujo normal) y datos inválidos (flujo de error) para verificar que el sistema acepta lo correcto y rechaza lo incorrecto.</li>
    <li><strong>Análisis de Valores Límite:</strong> En casos numéricos o de rangos, se han definido valores en los extremos de los límites permitidos para detectar errores <em>off-by-one</em>.</li>
</ul>

<h3>Cobertura de Combinación</h3>
<p>Se han diseñado casos de prueba (Test Cases) exhaustivos para cumplir con un nivel adecuado de cobertura de combinación de valores, probando todas las variaciones posibles:</p>
<ul>
    <li>Caso de éxito estándar.</li>
    <li>Casos de error controlado (excepciones esperadas).</li>
    <li>Casos con valores nulos o vacíos.</li>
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
<table>
  <thead>
    <tr>
      <th>Módulo</th>
      <th>Tipo de Test</th>
      <th>Cobertura Funcional</th>
      <th>Estado</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Dominio (Entities)</td>
      <td>Unitario</td>
      <td>Lógica de negocio (precios, validaciones)</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Persistencia (DAO)</td>
      <td>Integración</td>
      <td>CRUD completo y manejo de excepciones</td>
      <td>✅</td>
    </tr>
    <tr>
      <td>Controladores</td>
      <td>Integración (Mock)</td>
      <td>Flujos Web: Reservas, Usuarios, Pagos</td>
      <td>✅</td>
    </tr>
  </tbody>
</table>

<h2>🔍 Detalle de Pruebas Realizadas</h2>

<h3>1 Capa de Dominio (Unit Testing)</h3>
<p>Validación de la lógica pura de las entidades.</p>
<ul>
    <li><strong><code>ListaDeseos</code></strong>: Gestión de colecciones (añadir/eliminar) sin duplicados.</li>
    <li><strong><code>ListaDeseosId</code></strong>: Integridad de clave primaria compuesta (<code>equals</code> y <code>hashCode</code>).</li>
    <li><strong><code>Reserva</code></strong>:
        <ul>
            <li>Cálculo automático del precio total (<code>días * precioNoche</code>).</li>
            <li>Validación de coherencia de fechas (<code>fin > inicio</code>).</li>
        </ul>
    </li>
</ul>

<h3>2 Capa de Persistencia (Integration Testing)</h3>
<p>Pruebas contra base de datos en memoria (H2) o simulada, verificando integridad referencial y transacciones.</p>
<ul>
    <li><strong><code>ListaDeseosDAO</code></strong>: Ciclo de vida completo (Guardar -> Leer -> Actualizar -> Borrar).</li>
    <li><strong><code>ReservaDAO</code></strong>: Persistencia de grafos complejos (<code>Reserva</code> con <code>Inquilino</code> e <code>Inmueble</code> asociados).</li>
    <li><strong><code>InmuebleDAO</code></strong>:
        <ul>
            <li><strong>Cobertura de Excepciones:</strong> Verificación de comportamiento ante búsquedas de IDs inexistentes (retorno <code>null</code> controlado).</li>
        </ul>
    </li>
</ul>

<h3>3 Capa de Controladores (Controller Testing)</h3>
<p>Simulación de peticiones HTTP y sesión de usuario mediante Mockito.</p>
<ul>
    <li><strong><code>GestorReservas</code></strong>:
        <ul>
            <li>Redirección de seguridad (sin login).</li>
            <li>Flujo de <strong>Reserva Inmediata</strong> (Estado: <code>ACEPTADA</code>).</li>
            <li>Flujo de <strong>Solicitud Pendiente</strong> (Estado: <code>PENDIENTE</code>).</li>
        </ul>
    </li>
    <li><strong><code>GestorUsuarios</code></strong>:
        <ul>
            <li><strong>Login Exitoso:</strong> Inyección de usuario en sesión y redirección a home.</li>
            <li><strong>Login Fallido:</strong> Gestión de errores y retorno a vista de login.</li>
        </ul>
    </li>
    <li><strong><code>GestorPagos</code></strong>:
        <ul>
            <li>Procesamiento de pagos internos.</li>
            <li>Generación y persistencia de referencias de pago (UUID).</li>
        </ul>
    </li>
</ul>

<h2>Métricas y Resultados</h2>
<p>Todas las pruebas se ejecutan exitosamente mediante el ciclo de construcción de Maven (<code>mvn test</code>).</p>

<blockquote>
    <p><strong>Estado del Build:</strong> <code>BUILD SUCCESS</code> <strong>Tests Ejecutados:</strong> 32+ <strong>Fallos:</strong> 0</p>
</blockquote>

<img width="1146" height="356" alt="Resultado Tests Maven" src="https://github.com/user-attachments/assets/bbc34fe6-c2b0-4a85-a98d-64a8fab3ac14" />

<h2>Generación de sites</h2>
<p>Hemos generado los sites a través de SureFire con el comando <code>mvn clean test site</code>. A continuación vamos a adjuntar alguno de los muchos sites generados, como pueden ser:</p>

<ul>
    <li>
        <strong>SureFire Report</strong><br>
        <img width="1847" height="796" alt="SureFire Report" src="https://github.com/user-attachments/assets/7f5deb4c-97ed-42b9-9e97-0f5556c061ab" />
    </li>
    <li>
        <strong>Project team</strong><br>
        <img width="1857" height="706" alt="Project Team" src="https://github.com/user-attachments/assets/0f0d4ff5-96db-45bc-b97d-9bd4b76ae1a8" />
    </li>
</ul>