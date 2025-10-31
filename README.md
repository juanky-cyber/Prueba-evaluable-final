# Pets App

Este proyecto es una aplicación simple para mostrar un listado de mascotas.

Está compuesto por dos partes principales:

- **Backend (API REST en Java Spring Boot):** expone un endpoint `/pet/list` que devuelve una lista de mascotas en formato JSON.
- **Frontend (PHP puro):** consume la API y muestra el listado en una tabla usando Bootstrap para el estilo.

## ¿Cómo funciona?

1. El backend se ejecuta en Java y responde peticiones HTTP con información de mascotas.
2. El frontend, hecho en PHP, solicita los datos al backend y los muestra en una tabla en una página web.

## Aqui empieza el comentario que he realizado durante el proyecto

## Primer paso hacer un git clone del repositorio Pets-app
## Segundo creamos los application-propertios de local y neon dentro de resources
## Tercero creamos el dockerfile y los docker-compose de neon y local 
## Cuarto intento montarlo, algo falla, seguimos investigando 
## tras 1 hora probando cosas no lo consigo, no se me levanta, juro que es la primera vez que me pasa

## ESTO RELACIONADO CON EL NEON Y POSTGRE
Realmente aqui no me quede muy lejos, lo tenia bien hecho, pero estaba cometiendo un error muy estupido del que no pude darme cuenta en el momento, estaba lanzando el comando de docker compose -f docker-compose.local.yml up --build pero lo estaba lanzando desde la terminal fuera de la carpeta;
estaba lanzandolo desde esta direccion:

PS C:\Users\geaal\Desktop\GRADO SUPERIOR\2 DAWN\Despliegue de aplicaciones(Cipriano)\prueba-evaluable> 

cuando lo correcto era lanzarlo desde dentro de la carpeta como aqui:

C:\Users\geaal\Desktop\GRADO SUPERIOR\2 DAWN\Despliegue de aplicaciones(Cipriano)\prueba-evaluable\pets-app>


## ESTO DE ABAJO ES RELACIONADO CON EL LOCAL

Creé una carpeta para los scripts de inicialización de MySQL dentro del proyecto, en la ruta pets-app/docker/mysql/init/, y moví allí el archivo sql_mysql.sql. Hice esto porque MySQL en Docker solo ejecuta automáticamente los archivos .sql que se encuentran en la ruta /docker-entrypoint-initdb.d durante el primer arranque del contenedor.

Después, modifiqué el archivo docker-compose.local.yml para montar esta carpeta dentro del contenedor y así poder inicializar la base de datos con el script. También cambié el puerto expuesto del contenedor de MySQL a 3307, ya que mi máquina estaba utilizando el puerto 3306 con una instalación local de MySQL. En concreto, añadí la configuración para montar la carpeta con los scripts y configuré el puerto de la siguiente forma:

Montar el directorio de scripts SQL:
./docker/mysql/init:/docker-entrypoint-initdb.d

Configurar el puerto externo:
3307:3306

Para aplicar los cambios y permitir que MySQL ejecutara el script de inicialización, fue necesario eliminar cualquier volumen previo asociado al contenedor y reconstruir el entorno. Esto se realizó con los comandos:

docker compose -f docker-compose.local.yml down -v

docker compose -f docker-compose.local.yml up --build
 
Con estos cambios, la base de datos pets se crea automáticamente al iniciar el contenedor, junto con las tablas y datos iniciales definidos en el archivo sql_mysql.sql, y la aplicación Spring Boot puede conectarse correctamente al servicio MySQL en Docker.