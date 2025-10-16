# Necesidades del usuario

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
