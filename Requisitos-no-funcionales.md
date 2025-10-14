# **Requisitos no funcionales **

1.	Seguridad


	El sistema debe garantizar la autenticación de usuarios mediante credenciales seguras, ademas dicha información "sensible" (ej. contraseñas, datos de pago) debe almacenarse cifrada.


2.	Disponibilidad y fiabilidad


	El sistema debe estar disponible al menos el 99% del tiempo para consultas y reservas.
	Por otra parte debe garantizar que una reserva no pueda ser confirmada dos veces para el mismo inmueble y fechas (consistencia de datos).


3.	Escalabilidad


	El sistema debe soportar un número creciente de usuarios concurrentes sin degradar significativamente el rendimiento.


4.	Usabilidad


	La interfaz debe ser clara e intuitiva, permitiendo al usuario realizar reservas en un máximo de 3 pasos.


5.	Mantenibilidad

	La arquitectura en capas (presentación, negocio, dominio, persistencia) debe permitir modificar una capa sin afectar directamente las demás.


6.	Portabilidad


	El sistema debe poder ejecutarse en distintos sistemas operativos siempre que tengan soporte para la base de datos y el entorno de ejecución.