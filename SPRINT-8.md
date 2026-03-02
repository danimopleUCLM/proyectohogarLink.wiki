 Objetivo del Sprint
El objetivo principal de este sprint es abstraer la lógica de negocio y la estructura de datos que hemos implementado en el código fuente para plasmarla en modelos visuales estandarizados (UML). Esta documentación técnica servirá para comprender el comportamiento dinámico de la aplicación y la estructura estática de nuestra base de datos, facilitando la mantenibilidad y escalabilidad del proyecto.

 Entregables y Tareas
Durante este sprint, el equipo se centrará en la elaboración de tres tipos de diagramas fundamentales:

1. Diagramas de Casos de Uso (Comportamiento del Sistema)
Ilustran las funcionalidades de la plataforma desde la perspectiva de los diferentes actores involucrados.

Actores identificados: Visitante (Anónimo), Usuario (Genérico), Inquilino (Huésped) y Propietario (Anfitrión).

Diagramas a incluir:

Módulo Core y Usuarios: Registro, autenticación (login/logout), gestión de favoritos (Wishlist) y búsqueda de inmuebles.

Módulo de Reservas y Gestión: Flujo de solicitud de reserva, integración con la pasarela de pagos interna, y la gestión de solicitudes (aceptar/rechazar) por parte del propietario.

2. Diagrama de Clases (Estructura Estática y Modelo de Dominio)
Representa la estructura de nuestra carpeta entity y cómo se relacionan los datos en la aplicación.

Elementos clave a documentar:

Entidades principales (Inmueble, Reserva, Pago, Disponibilidad, SolicitudReserva).

Herencia de usuarios (Usuario padre de Inquilino y Propietario).

Relaciones de cardinalidad (1:N, N:M) y dependencias entre las clases.

Atributos principales y métodos de negocio relevantes.

3. Diagramas de Secuencia (Comportamiento Dinámico)
Muestran el paso a paso y la comunicación entre los diferentes componentes del patrón MVC (Actor -> Vista -> Controlador -> DAO -> Base de Datos) durante la ejecución de acciones críticas.

Flujos a documentar:

Realizar una Reserva: Desde que el Inquilino selecciona las fechas hasta que se genera la solicitud y se procesa el pago interno.

Publicar un Inmueble: Flujo del Propietario interactuando con el sistema para dar de alta un alojamiento, incluyendo la gestión de imágenes.

Aceptar/Rechazar Solicitud: Lógica de validación del Propietario y la simulación del reembolso en caso de rechazo.

 Herramientas Utilizadas
Lenguaje de modelado: UML (Unified Modeling Language).

Software de diagramación: PlantUML.

Integración: Los diagramas se exportarán en formato imagen y se mantendrá el código fuente de los mismos adjunto en esta Wiki para futuras modificaciones.