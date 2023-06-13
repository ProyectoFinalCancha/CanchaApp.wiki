## Integrantes: 

* `Lautaro Avila`
* `Valentín Sozzi`
* `Luca Rivera`


## Descripción del proyecto 

El presente proyecto esta destinado a ser usado por el área administrativa de un alquiler de canchas de Fútbol en la provincia de Neuquén, con la cuál  podrán administrar y/o gestionar las diferentes canchas con sus respectivos horarios, y asignárselas a diferentes grupos de jugadores, gestionando al usuario jugador dispuesto en actor de Representante o Delegado, el cual debe sacar el turno, registrarse (por única vez) para generar su usuario, y abonar la reserva de la cancha. 





## Cancha Up!  

`Cancha Up!`  es una aplicación desarrollada en el lenguaje Java, a través del Framework Intellij idea, está diseñado siguiendo la lógica de Driven Domain Design (Diseño Guiado por Dominio), por lo que tiene una formalidad en cuanto a su empaquetado de clases, librerias y propiedades.
Es administrado a nivel de bases de Datos por Postgresql, a través del entorno de PgAdmin 4. Se persisten los datos por medio de Datanucleus, a través del "Enhance". A través de maven se logra ejecutar el código, y por medio de Spring-boot se realiza la vinculación con el servidor y se logra correr el sistema en un navegador. 

La gestión de la misma se llevará a cabo tanto en aplicación Web como en Aplicación Mobile, y podrá ser usada tanto como el personal administrativo de la institución, como el usuario final (jugador). Diferenciandosé en los diferentes accesos y permisos a nivel de dominio que tendrán entre el usuario final y el encargado de las canchas. 

El sistema además contará con una amistosa interfaz para atraer al usuario,  contará con novedades y estadísticas sobre partidos y se estima seguir reforzando ideas a un futuro para hacer crecer a la misma. 
Contará con un sistema de "Matchmaking" en el que el usuario jugador que no tiene equipo, o a su vez, ha perdido o cancelado su cancha en su turno correspondiente (por diferentes razones), entrará en una tabla específica en la que quedará en lista de espera, para poder asignarse a un nuevo partido en el que haya falta uno o más jugadores.
El jugador podrá confirmar o cancelar dicho Match y abonar la diferencia correspondiente, o descontársela en caso de que ya haya abonado anteriormente. 





### Entidades : 

*   `Partido` 

*   `Encargado`

*   `Jugador`

   

### Roles de Usuario : 

* `Administrador`
: con la capacidad de lectura y escritura de datos 


* `Jugador`
: con la capacidad de registro por única vez de usuario, sacar o cancelar su turno para un partido, ver estadísticas de partidos y ver disponibilidad de horarios




### Apache Causeway

Apache Causeway trae implementado un usuario administrador por defecto denominado Sven, el cual está creado por un módulo específico de Apache denominado "Secman", el cual brinda el usuario administrador por defecto, la seguridad de autenticación con ByPass y la posibilidad de configurar la creación de usuarios por medio de Apache Shiro. Trae una paquetería de Roles de Usuarios y Seguridad de usuarios, dispuestas en forma de clases java, para poder crear nuevos usuarios y permisoss de roles, ya sea escritura como de lectura. 



