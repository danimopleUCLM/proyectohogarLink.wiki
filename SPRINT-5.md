## Objetivos y planificación del Sprint
Correcciones necesarias para la fase de lanzamiento de la versión 1.0, y creación de todas las tablas de la bbdd así como desarrollo en el back de las respectivas entidades y sus DAOs.

## Tareas y análisis

Corregimos todas las cosas que nos faltaban de la documentación y creamos la bbdd al completo en sq3lite. Se añaden las tablas correspondientes al diagrama de los apuntes: 
<img width="1220" height="1356" alt="image" src="https://github.com/user-attachments/assets/00220a05-73b6-4414-9154-019efd9bcd6f" />

Esto da lugar a las tablas: 
- Usuarios
- Inmuebles
- Disponibilidades
- Reservas 
- SolicitudesReserva
- Pagos
- ListaDeseos

Una vez creadas dichas tablas se procede a la implementación en el back. Se implementan todas las entidades con sus interfaces, los DAOs, y los respectivos métodos. 
Para la implementación del back vamos a seguir el modelo de capas definido en la imagen adjunta, el cual se divide en 3 capas:
* Capa de Persistencia: esta capa se va a dedicar a interactuar con la base de datos.
* Capa de Presentación: esta capa va a estar completada por los controllers, la responsabilidad de esta capa va a ser recibir peticiones web (HTTP) y gestionar la comunicación ejecutando la lógica del negocio, esta capa es la parte mas externa del Backend y se va a comunicar con el Frontend.
* Capa de dominio: en esta capa vamos a implementar todas nuestras entidades y sus métodos correspondientes, esta capa es la base de todo nuestro Backend.
Por último se procede a la realización de pruebas para verificar si las implementaciones funcionan y las tablas están correctamente creadas.
Se da lugar a las versiones:
Versiones: 
Versiones:


## Fechas del Sprint 
Este Sprint comenzará el 21 de Noviembre, y tendrá una duración de una semana y media, hasta el 1 de Diciembre.
