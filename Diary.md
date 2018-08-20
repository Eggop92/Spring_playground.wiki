### 20-08-2018 ###
He instalado la base de datos MySQL (con bastantes problemas). He cambiado el editor de código de CODE a ECLIPSE, pero aun asi no me gusta, faltan herramientas básicas, y la estetica me cuesta usarla, ademas estan mal hechos los contrastes en varios botones e inputs, por lo que se hace dificil de usar.

He creado una nueva rama para aprender a usar la conexion con la base de datos (aunque se llama build-REST).

Siguiendo el tutorial de Spring para la conexion a MySQL logre que compilase y ejecutase la recuperacion de datos y el guardado de una tabla de usuarios.



### 19-08-2018 ###
Usando un tutorial de Spring para un webRest he logrado compilar y ejecutar un pequeño servicio web. Los proximos pasos son: 
* Crear mas clases y toda una coleccion de metodos que nos permitan otener todos los datos de un entorno (operaciones de lista, obtencion, creacion, actualizacion y eliminado) para un solo ente.
* Establecer una relacion con la bbdd.
* Usar un posible ORM como lo es JPA.

Tutorial de Spring:http://spring.io/guides/gs/rest-service/

Comando para ejecutar el servicio: ./mvnw spring-boot:run

Url del servicio: http://localhost:8080/greeting?name=juan


### 18-08-2018 ###
He creado el entorno de desarrollo e instalado las herramientas que creo que voy a necesitar, como el ide CODE, maven y git. Ademas he creado el repositorio en GITHUB y lo he preparado con spring, pero al no lograr ejecutarlo correctamente he decidido no hacer comit hasta que este seguro de que funciona, o al menos de que compila.