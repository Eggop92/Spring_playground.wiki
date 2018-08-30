### 30-08-2018 ###

He descartado los tests por ahora.

He incluido la aplicación AngularJS para recoger los datos del backend, y poder mostrarlo en el frontEnd. Necesito aprender como configurar esa pagina y como llevar correctamente todos los archivos que necesita, incluidos CSS. He modificado el controlador de País para que se ajuste a las peticiones de Angular, y sorprendentemente hace mas fácil y elegante la gestión de estos datos en el backend.

* Ajustar el resto de Controladores y métodos a esta nueva versión.
* Aprender AngularJS para que sea navegable y poder cambiar la vista sin recargar la pagina.
* Asegurarme que los datos se cargan y guardan correctamente.

### 27-08-2018 ###

He intentado añadir y ejecutar algunos test. Sin embargo no he tenido éxito. He creado un test según el tutorial https://spring.io/guides/gs/spring-boot/ Pero parecía que IntelIJ no lograba saber que eso era un test y no hacia nada con el.

Luego intente añadir un JunitTest que IntellIJ proporciona y este si parecía funcionar y ejecutar, pero no tenia las mismas facilidades que el test de Spring.

Sin saber como, intellIJ pareció reconocer el primer test que había creado, y le dio colores e inspect code, pero aun no se bien como ejecutarlo, ni que condiciones poner o usar.

* Incluir diferentes TestCases para los métodos que tenemos hasta ahora y averiguar como hacerlos funcionar correctamente.

### 26-08-2018 ###

Hoy he arreglado los fallos que había ayer con el bean. Al investigar he visto que nadie trae los beans como parámetros, siempre se traen cada elemento del propio bean por parámetro. Me parece un poco rollo, sobretodo para grandes formularios, o entidades con muchos datos.

Coloque un basecontroller del que pueden descender ambos controladores, para funcionalidad común, aunque aun no he encontrado ninguna (esperaba que un parseBody pudiera ir ahí, pero no).

He investigado un poco sobre incluir una pagina AngularJS al sistema, que pudiera recoger la utilizar la API que hemos creado hasta ahora.

* Incluir una single page aplication con AngularJS que alimente la API que hemos creado.
* Incluir un sistema de autenticación al sistema, para que no cualquiera pueda modificar los datos creados.

### 25-08-2018 ###

He creado los beans para pais y usuario, y cambiado los controladores a los nuevos beans, de manera que se evita el bucle infinito de los fetch.

No confío en que pueda ponerlos en el request, y que se lea el bean entero, ya que por ejemplo, ¿Como se guardara el Pais en el usuario? Hay que meter el pais entero...

### 24-08-2018 ###

He creado una segunda entidad País. Tras comprobar que funcionaba correctamente, he creado una relación bidireccional entre usuario y país. Parecía que todo iba bien, pero al tratar de hacer un fetch de un usuario con un país, ha dado error. Creo que es por lo mismo que pasa en el trabajo, que hay una relación doble y entra en un bucle infinito de fetch'es. Supongo que tendré que crear los beans para evitar este tipo de problema.

* Crear beans para país y usuario e insertarlos en los request y answers.

### 23-08-2018 ###

Finalizada la funcionalidad básica del controlador de usuarios, incluido el PUT que estaba dando problemas.

Respecto a la base de datos, he visto que la propiedad spring.jpa.hibernate.ddl-auto=create puesta en aplication.properties hace que cada vez que se inicia el programa, se cree de nuevo la base de datos. Esta pensado para poder ejecutar los tests sin problemas.

* Averiguar como crear tests.
* Averiguar como evitar que se resetee la bbdd.

### 22-08-2018 ###

He cubierto de funcionalidad basica (crear, obtener, modificar, borrar y obtener todos) del controlador para usuarios. He de saber bien porque no funciona correctamente el comando del PUT, porque espera los parametros por URL en lugar de por el body.

He descubierto que cada vez que lanzo el comando de nuevo, los datos que había en la bbdd se borran. Es decir, mientras que el programa esta ejecutándose, los datos son persistidos en la bbdd, puedo hacer un select y obtener los datos, pero cuando reinicio el programa del servidor, estos datos persistidos desaparecen. Tengo que averiguar porque.

Un problema personal no me permitió acabar de hacer lo que estaba haciendo y por ello no hice commit.

### 21-08-2018 ###

He cambiado la maquina virtual por el host en windows. He vuelto a usar CODE en windows y va mucho mejor que en la MV. He tenido un problema al reproducir el entorno en windows y es que al descargar la app desde github, no habia una carpeta llamada .mvn con unas clases necesarias para el correcto funcionamiento. Esta carpeta venia en el set inicial que se descargaba del spring inicializer, pero no estaba subida a git.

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