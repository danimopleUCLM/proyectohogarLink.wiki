# Sprint 8: Diseño de Arquitectura y Documentación UML (HogarLink)

> [!NOTE]
> **Objetivo Principal** El objetivo central de este sprint es abstraer la lógica de negocio y la estructura de datos implementada en el código fuente, para plasmarla en modelos visuales estandarizados (UML). Esta documentación técnica servirá para comprender el comportamiento dinámico de la aplicación y la estructura estática de la base de datos, facilitando el mantenimiento y la escalabilidad del proyecto.

## Estado de Progreso de las Tareas
- [ ] Diseñar Diagramas de Casos de Uso (Módulo Core y Reservas).
- [ ] Construir el Diagrama de Clases del dominio (`entity`).
- [ ] Elaborar Diagramas de Secuencia para los flujos críticos.
- [ ] Integrar los diagramas exportados en la Wiki.

## Entregables y Documentación

### 1. Diagramas de Casos de Uso (Comportamiento del Sistema)

Estos diagramas ilustran las funcionalidades de la plataforma desde la perspectiva de los diferentes actores involucrados.

* **Actores identificados:** Visitante (Anónimo), `Usuario` (Genérico), `Inquilino` (Huésped) y `Propietario` (Anfitrión).
* **Módulos documentados:**
    * **Core y Usuarios:** Registro, autenticación (login/logout), gestión de favoritos (*Wishlist*) y búsqueda de `Inmueble`.
    * **Reservas y Gestión:** Flujo de `SolicitudReserva`, integración con la pasarela de `Pago` interna, y la gestión de aprobación por parte del propietario.

<details>
<summary><b>Ver Diagramas de Casos de Uso</b></summary>
<br>

<img width="1280" height="668" alt="image" src="https://github.com/user-attachments/assets/b240b228-c49a-4af9-b230-fa643ced4134" />
<img width="691" height="869" alt="image" src="https://github.com/user-attachments/assets/cb154554-c75a-4aa9-ab81-77241ac13f99" />
</details>

### 2. Diagrama de Clases (Estructura Estática)

Representa la estructura de nuestro paquete `entity` y cómo se relacionan los datos a nivel de base de datos (JPA/Hibernate).

* **Entidades Principales:** `Inmueble`, `Reserva`, `Pago`, `Disponibilidad`, `SolicitudReserva`, `ListaDeseos`.
* **Herencia:** `Usuario` como clase padre de `Inquilino` y `Propietario`.
* **Relaciones:** Cardinalidades (1:N, N:M) y dependencias de composición.
<img width="636" height="785" alt="image" src="https://github.com/user-attachments/assets/176ed2c7-39c0-4279-8feb-24bb5cab7ba0" />

> [!TIP]
> **Nota de Implementación:** El diagrama se centra en los atributos vitales y métodos de negocio, omitiendo *getters* y *setters* estándar para mantener la legibilidad.

### 3. Diagramas de Secuencia (Comportamiento Dinámico)

Muestran la comunicación paso a paso entre los diferentes componentes de nuestra arquitectura MVC (Actor ➡️ Vista ➡️ Controlador ➡️ DAO ➡️ BD) durante las acciones críticas.

**Flujos Documentados:**

1.  **Realizar una Reserva:** Desde que el `Inquilino` selecciona las fechas en `GestorReservas` hasta que se genera la `SolicitudReserva` y se procesa el `Pago` interno.
2.  **Publicar un Inmueble:** Flujo del `Propietario` interactuando con el `GestorInmuebles` para registrar un alojamiento, incluyendo la gestión de la imagen en Base64.
3.  **Gestionar Solicitud:** Lógica del `Propietario` (Aceptar/Rechazar) y la simulación del reembolso a través del `GestorPagos`.

#### Diagramas:

<img width="1600" height="1426" alt="image" src="https://github.com/user-attachments/assets/1208a116-9526-4965-a8ed-fe967efe1b16" />
<img width="1600" height="1305" alt="image" src="https://github.com/user-attachments/assets/c9498457-846f-4051-a155-f2408f748067" />
<img width="1600" height="964" alt="image" src="https://github.com/user-attachments/assets/b2edb2ef-5118-4869-b1e3-5aeb08460945" />
<img width="1600" height="1416" alt="image" src="https://github.com/user-attachments/assets/22d80afc-66c9-4f39-bb3e-3d346e1cd71d" />
<img width="1600" height="992" alt="image" src="https://github.com/user-attachments/assets/3f177f7e-f9e8-42d3-ade3-c12fabf21776" />

## Stack de Modelado

| Herramienta | Uso |
| :--- | :--- |
| UML | Lenguaje de Modelado Unificado (Estándar visual). |
| PlantUML | Generación de diagramas As-Code incorporados en esta Wiki. |
| Spring Boot MVC | Arquitectura reflejada en los Diagramas de Secuencia. |