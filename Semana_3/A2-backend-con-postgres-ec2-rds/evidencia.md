# Evidencia: conexión del backend a PostgreSQL en RDS

Para esta actividad conecté el backend de Java con Spring Boot, desplegado en EC2 con Docker, a PostgreSQL en Amazon RDS.

## 1. Base de datos disponible

Reutilicé la instancia RDS existente `my-first-database` y ajusté su configuración para la actividad. En la consola se ve que usa PostgreSQL y está disponible.

![Instancia PostgreSQL disponible en RDS](./01-rds-disponible.png)

## 2. Regla de seguridad de RDS

Configuré la conexión entre RDS y EC2 mediante los grupos de seguridad generados por AWS. La captura muestra una regla de entrada para PostgreSQL en el puerto `5432`, cuyo origen es el grupo de seguridad asociado a EC2.

![Regla de entrada de PostgreSQL para el grupo de seguridad de EC2](./02-reglas-seguridad-rds.png)

## 3. Conexión desde EC2

Como la instancia no tenía una base de datos inicial, primero me conecté a `postgres` y creé manualmente `appdb`. Después comprobé la conexión con `\conninfo`: la captura muestra `appdb`, el puerto `5432` y una conexión cifrada con TLS.

![Resultado de conninfo en PostgreSQL](./03-conexion-postgresql.png)

## 4. Registro de la API consultado en RDS

El proyecto ya tenía la dependencia de PostgreSQL y un perfil para este motor. En EC2 modifiqué el `.env` y `docker-compose.yml` para usar RDS en lugar del PostgreSQL local, y configuré `sslmode=require` para cifrar la conexión.

Probé la API desde Postman y consulté los datos directamente en RDS con `psql`. La captura muestra las tablas `productos` y `usuarios`, y un producto en el resultado de la consulta.

![Producto consultado en PostgreSQL mediante psql](./04-producto-consultado-rds.png)

## 5. Preguntas de reflexión

### ¿Por qué la base de datos no tiene acceso público? ¿Quién puede conectarse a ella?

La base de datos no tiene acceso público por seguridad, ya que no es necesario exponerla directamente a internet. En mi práctica, configuré el grupo de seguridad para permitir conexiones a PostgreSQL desde mi instancia EC2.

De esta manera, solo pueden conectarse las instancias que tengan el grupo de seguridad autorizado, acceso de red y las credenciales correctas de la base de datos.

### ¿Qué diferencia hay entre tener PostgreSQL en un contenedor y tenerlo en RDS?

Cuando tengo PostgreSQL en un contenedor, debo encargarme de su configuración, almacenamiento y mantenimiento. En cambio, con RDS, AWS se encarga de administrar la infraestructura y parte del mantenimiento de la base de datos.

Además, en mi práctica, al tener la base de datos separada del backend, puedo reiniciar o eliminar el contenedor de mi aplicación sin perder los datos almacenados en RDS.

### Según el modelo de responsabilidad compartida, ¿qué hace AWS por ti en RDS que en EC2 tendrías que hacer tú?

Con RDS, AWS se encarga de administrar la infraestructura, el sistema operativo y tareas de mantenimiento, como las copias de seguridad y las actualizaciones, según la configuración elegida.

Si tuviera PostgreSQL instalado en una instancia EC2, tendría que encargarme de esas tareas por mi cuenta. Sin embargo, al utilizar RDS, sigo siendo responsable de configurar los permisos de acceso, las credenciales y administrar mi base de datos.

### ¿Por qué la contraseña va en el `.env` del servidor y no en el código?

Utilizo el archivo .env en mi instancia EC2 para mantener la contraseña de la base de datos separada del código y evitar que se suba accidentalmente al repositorio. Esto también me permite cambiar las credenciales directamente en el servidor, sin necesidad de modificar el código de la aplicación en mi equipo local.

Como medida adicional de seguridad, es importante proteger el archivo .env y limitar quién puede acceder a él en el servidor.

### ¿Por qué RDS exige SSL aunque la base de datos no sea pública?

Aunque mi base de datos RDS sea privada, la información sigue viajando por la red entre mi instancia EC2 y la base de datos. Los grupos de seguridad permiten controlar quién puede conectarse, mientras que SSL protege la información que se transmite, como las credenciales y las consultas.

En esta práctica utilicé sslmode=require para garantizar que la conexión estuviera cifrada. De esta manera, no solo restringí el acceso a la base de datos, sino que también protegí la información durante la comunicación.
