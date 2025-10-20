## Objetivos y planificación del Sprint
Creación de la bbdd en local y arreglo de ramas en github

## Tareas y análisis
<img width="2196" height="350" alt="image" src="https://github.com/user-attachments/assets/2e00b0fa-b4ac-4d62-abfe-40f2d9850016" />

Descargamos el mongoDB Compass y el mongoDB Atlas para la creación de una bbdd llamada prueba con una única tabla llamada users. Realizamos pruebas en local enlazando la base de datos con nuestro proyecto para probar la nueva funcionalidad implementada (añadir users), una vez validado que funciona bien y los users se añaden correctamente, procedemos a la creación de las ramas de github en base a las necesidades de nuestro proyecto (features, hotfix, development y main) ya que las que teniamos antes no eran correctas. Después, ampliamos la funcionalidad de la bbdd prueba, permitiendo que todos los integrantes puedan acceder con sus credenciales. Realizamos pruebas para ver que se pueden añadir users desde distintos equipos y que la tabla se actualiza correctamente, permitiendo a cada usuario ver lo que habia añadido otro. Esto corresponde a las versiones: 
* 0.3.0 → Commit — Integración MongoDB. Se añaden dependencias de spring-boot-starter-data-mongodb y configuración en application.properties. Introduce una nueva tecnología (MongoDB), pero no cambia el comportamiento actual si no se usa. (1 Oct). 
* 0.3.1 → Commit — Merge development con feature/inicio-sesion. Cambios menores y fusiones en greeting.java, result.html, greeting.html. No rompe compatibilidad, solo integra mejoras de otra rama. (1 Oct) 
* 0.4.0 → Commit — Formulario User + conexión a MongoDB (2 Oct) Se crean: User.java y UserRepository.java. Controladores en WebController para /users. Formulario en greeting.html para insertar y listar usuarios. Ahora la aplicación tiene un CRUD parcial con MongoDB. Esto es una nueva funcionalidad significativa, pero mantiene compatibilidad. 
* 0.4.1 → Commit — Configuración MongoDB Atlas (2 Oct).

## Fechas del Sprint 
Este Sprint comenzará el 30 de Septiembre, y tendrá una duración de dos semanas, hasta el 14 de Octubre.
