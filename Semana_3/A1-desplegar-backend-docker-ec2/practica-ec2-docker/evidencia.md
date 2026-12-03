# Evidencia de despliegue: Backend Dockerizado en AWS EC2

En este documento registro el resultado y las evidencias del despliegue de la API en Java (Spring Boot) usando Docker y Docker Compose dentro de una instancia EC2 de AWS, siguiendo la guía de `activity.md` y documentando las adaptaciones que hice durante el proceso.

---

## 1. URL de la API desplegada

- **Repositorio desplegado:** https://github.com/JPCanas-dev/RIWI-AWS-EC2-DOCKER-APP.git
- **URL base de la API:** `http://3.145.192.123:8080`
- **Endpoint de verificación (público):** `http://3.145.192.123:8080/api/health`
- **Endpoint de productos (protegido):** `http://3.145.192.123:8080/api/productos`

El endpoint `/api/health` es público y responde directamente desde el navegador con el estado del servicio (`product-api`). En cambio, `/api/productos` está protegido con autenticación JWT: si intento abrirlo directo en el navegador sin enviar un token en la cabecera, la API responde `401 Unauthorized`. Para probarlo correctamente utilicé Postman, registrando un usuario, iniciando sesión para obtener el token JWT y usándolo en las peticiones protegidas.

---

## 2. Evidencia del funcionamiento de la API

### Health check en el navegador

Al consultar `http://3.145.192.123:8080/api/health` desde el navegador (usando `http`, sin SSL), la API respondió con un JSON indicando `"status": "UP"` para el servicio `"product-api"`.

![Respuesta de /api/health en el navegador](./01_url_api_health_up.png)

### Pruebas completas de la API en Postman

Para probar todos los endpoints en la nube reutilicé la colección `Product API - Pruebas (Puerto 8080)` y cambié la variable `baseUrl` para apuntar a `http://3.145.192.123:8080`.

![Configuración de baseUrl en Postman](./02_rstas_api_postman_pt1.png)

Ejecuté la colección completa desde el Runner de Postman (13 peticiones en total), incluyendo verificación de health check, acceso sin token (`401`), registro y login con JWT, y el flujo CRUD de productos (`POST`, `GET`, `PUT` y `DELETE`).

![Lista de peticiones en el Runner de Postman](./02_rstas_api_postman_pt2.png)

Al finalizar la ejecución, las 22 validaciones configuradas pasaron con `0` errores y un tiempo de respuesta promedio de `310 ms`, incluyendo `GET 09 - Listar Productos (200)`.

![Resultados del Runner de Postman](./02_rstas_api_postman_pt3.png)

Después de correr la colección, Postman almacenó automáticamente en sus variables el `jwtToken` generado y el `productId` utilizado durante las pruebas.

![Variables actualizadas tras la ejecución en Postman](./02_rstas_api_postman_pt4.png)

<!-- Espacio opcional para anexar una captura individual de la respuesta JSON de GET /api/productos en Postman -->

---

## 3. Evidencia de los contenedores

Dentro de la instancia EC2, en la carpeta del proyecto (`~/RIWI-AWS-EC2-DOCKER-APP`), ejecuté `docker compose ps` para confirmar que el servicio quedó corriendo correctamente:

- **Contenedor:** `product-api-app`
- **Servicio / Imagen:** `product-api` / `riwi-aws-ec2-docker-app-product-api`
- **Comando:** `"java -jar app.jar"`
- **Estado:** `Up 27 minutes (healthy)`
- **Puertos mapeados:** `0.0.0.0:8080->8080/tcp`, `[::]:8080->8080/tcp`

![Salida de docker compose ps en la instancia EC2](./03_docker_compose_ps.png)

<!-- Espacio reservado por si se requiere actualizar la captura de docker compose ps luego de nuevas pruebas -->

---

## 4. Evidencia de las reglas de seguridad

En el grupo de seguridad de la instancia (`sg-0c2860cb1fe407a42`) configuré dos reglas de entrada:

| Tipo | Protocolo | Puerto | Origen | Propósito |
| --- | --- | --- | --- | --- |
| SSH | TCP | `22` | `191.156.246.162/32` | Permitir conexión SSH únicamente desde mi IP pública |
| TCP personalizado | TCP | `8080` | `0.0.0.0/0` | Permitir acceso público desde internet a la API |

De esta forma el acceso administrativo por SSH queda restringido solo a mi conexión, mientras que el puerto `8080` queda abierto para recibir peticiones hacia el backend.

![Reglas de entrada del grupo de seguridad en AWS](./04_reglas_de_entrada.png)

<!-- Espacio reservado por si se actualiza la captura de reglas de entrada -->

---

## 5. Respuesta a las preguntas de la Parte 6

### 1. ¿Cambió la IP pública al detener y volver a iniciar la instancia?

Sí, cambió. Al detener la instancia EC2 y volverla a encender, AWS liberó la IP pública que tenía antes (`3.145.192.123`) y le asignó una IPv4 pública nueva, porque no estaba usando una Elastic IP fija. Por eso, después de encenderla, tuve que revisar la pestaña **Detalles** en la consola de EC2 para ver la nueva IP y actualizar la variable `baseUrl` en Postman antes de hacer las pruebas otra vez.

### 2. ¿La API responde sola después de reiniciar?

No arranca sola si el servicio en `docker-compose.yml` no tiene configurada una política de reinicio como `restart: unless-stopped`. En ese caso, aunque la instancia encienda y Docker esté activo, el contenedor queda detenido hasta que me conecte por SSH y vuelva a ejecutar `docker compose up -d`. Si se agrega `restart: unless-stopped` en el `docker-compose.yml` (y el servicio de Docker está habilitado al inicio), ahí sí levanta automáticamente al encender la instancia y la API responde sola usando la nueva IP pública.

### Análisis extra: Uso de H2 como base de datos en memoria (RAM)

Como el backend usa **H2 en memoria**, todos los usuarios y productos que se crean durante las pruebas se guardan únicamente en la RAM mientras la aplicación está corriendo. Al detener la instancia o reiniciar el contenedor, esa memoria se limpia por completo, así que cuando la API vuelve a arrancar la base de datos empieza vacía otra vez y hay que registrar los datos de nuevo.

---

## 6. Notas sobre las diferencias respecto a la actividad

Durante el despliegue hice un par de ajustes respecto a la guía original para adaptarlo a mi equipo y entorno:

- **Permisos de la llave `.pem` en Windows:** Como trabajé desde PowerShell en Windows y ahí no existe `chmod 400`, usé `icacls` para restringir los permisos del archivo `.pem` y que el comando `ssh` no lo rechazara.
- **Sistema operativo y usuario:** En lugar de Amazon Linux 2023 (`ec2-user` y `dnf`), usé **Ubuntu Server 24.04 LTS**, así que me conecté con el usuario `ubuntu` e instalé Docker usando `apt`.
- **Swap y cambio de red:** Configuré 2 GB de swap de forma preventiva para que Java con Spring Boot no se congelara por falta de memoria. También me pasó que al cambiar de red de internet no me dejaba entrar por SSH porque mi IP cambió; solo tuve que actualizar la regla del puerto `22` en el grupo de seguridad con mi nueva IP y listo.
- **Almacenamiento de la instancia (64 GiB):** La instancia quedó con 64 GiB asignados en lugar de 20 GiB, ya que en EC2 solo es posible aumentar el tamaño del disco y no reducirlo una vez creado.
