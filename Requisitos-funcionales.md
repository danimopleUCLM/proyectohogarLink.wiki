# **Requisitos funcionales:**

1.	Gestión de usuarios

	El sistema debe permitir registrar, modificar y eliminar usuarios (propietarios e inquilinos), además debe validar credenciales de inicio de sesión.

2.	Gestión de inmuebles

	El propietario debe poder dar de alta un inmueble con sus datos (dirección, precio, disponibilidad, políticas de cancelación, etc.) y poder modificar o eliminar sus inmuebles registrados.

3.	Disponibilidad y reservas

	El sistema debe mostrar la disponibilidad de los inmuebles.
	El inquilino debe poder realizar solicitudes de reserva.
	El sistema debe permitir confirmar o rechazar una reserva.

4.	Pagos

	El sistema debe permitir al inquilino realizar pagos a través de métodos disponibles (transferencia, tarjeta de crédito, débito, PayPal) y generar y almacenar una referencia de pago única (UUID).

5.	Notificaciones

	El sistema debe enviar notificaciones de confirmación y cancelación (si la hubiera) de reserva al inquilino y al propietario.

6.	Gestión de reservas

	El sistema debe permitir listar reservas activas y su historial.
	El sistema debe registrar fecha, estado y método de pago en cada reserva.