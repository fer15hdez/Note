# Docker
- To start the project is used the command "docker-compose" in the v2 is "docker compose"

## Manage imges

`docker image --help`: show all the command available.  
`build:` to build a image from a ***dockerfile***  : Ex. docker build -t nameImage:tag /path/dockerfile o `docker build -f Dockerfile-dev -t mi-imagen:dev .` apartir de un archivo dockerfile con nombre personalizado.    
`history`: show the history of a image, how was build.  
`inspect`: detail and inside of a image. `sudo docker image inspect IMAGE ID`  
`docker image ls`: show all the download images.  
`docker image ls -a`: muestra imágenes intermedias.  
`-q`: para ver los números de identificación.  
`prune`:  borrar todas las imágenes que no estés utilizando.  
`docker image tag` **server:tagname** `newName/newName:latest` :  change the name of repository.  
`docker image tag` **idImage** `newName/newName:latest` :   change the name of repository.  
`docker image rm $(docker images --filter since=b721d1cdaac7 -q) -f`: Delete the image and the intermediate images  
`docker tag <imagen_actual>:<tag_actual> <nuevo_nombre>:<nuevo_tag>`: Cambiar el nombre y tag (Crea una referencia a la imagen original). Si se desea borrar la anterior imagen se de hacer manualmente (rmi al tag).    
`docker rmi <image_id>`: elimina la imagen por el id.  
`docker rmi <repository>:<tag>`: Eliminar por nombre.  
`docker rmi <id1> <id2>`: Eliminar varias imagenes.  
`docker rmi -f <image_id>`: Forzar eliminación (se usa si la imagen está en uso por un contenedor parado o referenciado por otra imagen).  
- Docker puede tener mas de una <imagen_nombre>:<tag> apuntando a una misma imagen (el id es el identificador hacia donde apunta).  


### Descargar una imagen de un repositorio
```pull```: download images from a repository. Ex: ```docker image pull ubuntu```.  
```docker image pull ubuntu:xenial```: a specific version.  
```docker pull nameUser/nameImage```: son imagenes de usuarios.  
```push```: upload a image to a repository.  

```docker rmi <nombre de la imagen>```: to remove image.    
```docker rmi <nombre_imagen> <nombre_imagen> <nombre_imagen> ...```: elimianr varias imagenes. Puede ser con el ID o el nombre.  
```rm```:  to remove container.  

### Comandos básicos con imágenes  
```ls```: para saber las imágenes que tienes en tu equipo.   
  
### Save images
`sudo docker save nameImage | gzip > /path/nameImage.tar.gz`  
`sudo docker load  < ruta/nombrecontainercomprimido.tar`  
`sudo docker load -i  nameContainerOrImage.tar.gz`  


***

## Manage Container
```docker container --help```  
```docker run atareao/hola```: create and start a container.  
```docker ps```: show all the container.  
```docker container ls```: show all the container.  
```docker ps -a```: show all the container, even stoped.  
`docker logs <nombre_o_id>`: Ver todos los logs.  
*Los contenedores se ejecutan solo mientras se ejecuta su comando predeterminado*
*(**Mantiene ejecutandose el contenedor**)Para iniciar una sesión pseudo-TTY con el contenedor, podemos usar el indicador **-t** . El contenedor no saldrá hasta que finalice la sesión.*

### Export and Import
*docker export [CONTAINER ID] > /home/export.tar* : Export
*cat /home/export.tar | docker import - some-name:latest*: Import 

### Naming Container
```docker run -d --name myContainer atareao/hola``` : Create a container.    
Si intentas llamar a dos contenedores por el mismo nombre, como te puedes imaginar, se producirá un error, y no iniciará el segundo contenedor.  

```docker container rename ID newName```: rename a container.  
*sleep 100* : stay the container runing. Puting in end of line. Ex: *docker run atareao/hola sleep 5*  
*-e*: allows passing environment variables.  
*--rm*: delete the container when it is stoped.  
*--network [nameOfNetwork]*: define a que red va a pertenecer

### Start, stop and pause
```docker start IDcontainer```:  run a previously created container.  
```docker stop IDcontainer```:  
```docker restart 1e0e92b8255e```:  
```docker pause 1e0e92b8255e```:  
```docker unpause 1e0e92b8255e```:  

`*-d` : ejecuta el container en 2do plano.  

### Listar contenedores
*Filtrados por estado*
`docker ps -a -f status=exited`

### Borrar una lista de contenedores
`docker rm $(docker ps -a -f status=exited -q)` : The param -q give the list to be raise.

### Copying between host and container
`docker cp archivo.txt midocker:/toDir`  
`docker cp midocker:archivo2.txt /toDirInHost`

### Exponiendo puertos
`docker run -d -it --name test01 -p 81:80 nginx:alpine`: option `-p` when [host port]:.[contianer port]. `-it` option to run container and iteract in the terminal.   

### Exponiendo volúmenes
`-v`: ex. `docker run -d -p  80:80 -p 443:443 -v "$(pwd)"/dir/host:/dir/of/docker --name nameContainer atareao/imageDocker`  
*Nota* : Para evitar problemas con **permisos** el dir del host se debe crear antes de iniciar el contenedor, sino docker crea el dir con permisos root.

### Inside to container
`docker exec -it midocker bash`: permite trabajar desde la terminal en el container.  
`exit`: salir del container.  
`docker attach <container_name_or_id>`: docker attach command lets you connect your terminal's standard input, output, and error streams directly to a running container's primary process (PID 1). It allows you to view its live output or interact with it in real-time.  
  - **To Detach safely (leave running):** Press Ctrl + P followed by Ctrl + Q.  
  - **To Exit and Kill the container:** Press Ctrl + C (or type exit if the primary process is a shell).  
    - Note: If the container was not originally started with interactive terminal flags (-it), the Ctrl + P, Ctrl + Q sequence will not work, and Ctrl + C will be your only way out, which will stop the container.  

 #### docker attach vs docker exec
   These two commands are frequently confused, but they serve entirely different purposes:

   | Feature | docker attach | docker exec |
   | --- | --- | --- |
   | **Target** | Connects to the existing main process (PID 1). | Spawns a brand new process inside the container. |
   | **Typical Use** | Viewing live application logs or interacting with a running REPL/shell script. | Opening a fresh bash/sh terminal session to debug inside the file system. |
   | **Command Example** | docker attach my-container | docker exec -it my-container /bin/bash |
   | **Impact of Ctrl+C** | Can kill the container if it terminates the main process. | Only kills the temporary session; the container stays up. |
#### When NOT to use it
- **For regular log viewing:** Use docker logs -f instead. It streamed-follows logs without risk of locking up your main application or accidentally stopping it.  
- **To poke(hurgar) around the container:** Use docker exec to safely get a shell prompt.  

### Delete container
`docker rm midocker`: Delete one by one.  
`docker container prune`: Delete all stopped container.   

### Conecting container
`*--link,` añade una nueva entrada en el `/etc/hosts` que apunta al IP del contenedor identficado por `--link=CONTAINER_NAME`.  

## Run Specific image
### PostgreSQL
`docker run -d --name postgres -e POSTGRES_PASSWORD=mysecretpassword -p 5432:5432 postgres`

### Node para ejecutar un contenedor temporal 
`docker run --rm -v .:/app -w /app node:18-alpine sh -c "npm config set strict-ssl false && npm install redis --package-lock-only"`

***

## Dockerfile
1. `ADD` Copia un archivo o directoro del origen al destino y lo añade al filesystem. Files and directories can be copied from the build context, a remote URL, or a Git repository.   
   - `ADD [OPTIONS] <source> ... <dest>`
     `ADD [OPTIONS] ["<src>", ... "<dest>"]`  
   - `ADD file1.txt file2.txt /usr/src/things/`: Se pueden copiar varios archivos de origen para el destino especificado.  
   - `ADD https://example.com/archive.zip /usr/src/things/`: En el source se puede usar una url. `ADD` descarga el contenido de la url y lo copia en el destino. Si el final de la url no es un archivo debe terminar en / sino crea un archivo con el nombre de la última palabra.    
     `ADD git@github.com:user/repo.git /usr/src/things/`   
   - `COPY [--chmod=<perms>] <src> ... <dest>`: Soporta la notación octal(755) y simbólica (+x, g=u).   
      - `--chmod` la bandera no se puede usar cuando se crea una imagen windows.   
1. `COPY`:  Copia un archivo o directoro del origen al destino y lo añade al filesystem.    
    - `COPY [OPTIONS] <src> ... <dest>`
    - `COPY [OPTIONS] ["<src>", ... "<dest>"]`
    - You can specify multiple source files or directories with `COPY`. The last argument must always be the destination.  
    - Si se especifican numerosos archivos o directorios de origen el destino debe ser un directorio y debe terminar en `/`.  
    - `COPY` acepta la bandera `--from=<name>`, esto permite especificar el origen de una etapa de construcción, un contexto o una imagen.  
      ```dockerfile 
         FROM golang AS build
         WORKDIR /app
         RUN --mount=type=bind,target=. go build -o /myapp ./cmd

         COPY --from=build /myapp /usr/bin/
      ```
1. `CMD` el agumento que pasas por defecto.  
   - Formato Exec (Recomendado): `CMD ["python3", "app.py"]`:  Ejecuta el proceso de forma directa sin usar un shell intermediario. Usa corchetes y comillas dobles.   
   - Formato Shell: `CMD python3 app.py`: Escribe el comando de manera directa como en la terminal. Se ejecuta a través de `/bin/sh -c`.  
   - ``` dockerfile
      ENTRYPOINT ["python3"]
      CMD ["app.py"]
     ``` 
    - Como argumentos para ENTRYPOINT: Si defines un ENTRYPOINT, CMD sirve para pasarle los valores o parámetros predeterminados que el usuario puede cambiar al iniciar el contenedor.  
1. `ENTRYPOINT` define el comando principal y fijo que se ejecutará cuando se inicie un contenedor. 
      - Cualquier argumento que se proporcione al comando `docker run` se añade al ENTRYPOINT comando.   
      - A diferencia de CMD, los argumentos que se pasan al correr el contenedor se añaden como parámetros a este comando en lugar de reemplazarlo.  
      - Forma Exec (recomendada): `ENTRYPOINT ["executable", "param1"]` -> Ejecuta el proceso de forma directa sin usar un shell intermediario.    
      - Forma Shell: `ENTRYPOINT comando param1` -> Escribe el comando de manera directa como en la terminal.  
      - Fijo y principal: Convierte tu contenedor en un ejecutable que siempre corre el mismo programa base.  
      - Para sobrescribir el ENTRYPOINT de una imagen de Docker directamente desde la línea de comandos (CLI), debes usar la bandera --entrypoint al momento de ejecutar el contenedor con docker run.  
         `docker run --entrypoint [nuevo_comando_o_ruta] [nombre_imagen] [argumentos_adicionales]`  
         `docker run --entrypoint ls ubuntu -ltr /bin`: Lista los elementos que contiene el dir /bin. `-ltr /bin` son los argumentos adicionales que se le pasan a ls.  
         - Solo acepta el ejecutable: A diferencia de la configuración en un Dockerfile, la bandera --entrypoint en la CLI solo acepta un único comando o ruta binaria. Si necesitas pasarle parámetros iniciales a ese comando, debes escribirlos después del nombre de la imagen.  
         - Limpia el CMD por defecto: Al sobrescribir el ENTRYPOINT desde la CLI, cualquier instrucción CMD que tuviera la imagen por defecto queda completamente anulada e ignorada.  
1. `ENV` permite declarar una variable de entorno en el contenedor.  
1. `EXPOSE` Indica que el contenedor utiliza los puertos especificados durante su ejecución. Esta instrucción no publica los puertos, es sólo de carácter informativo. Sólo se usará si se inicia el contenedor con la
opción -P. Ex. *EXPOSE 8080*  or *EXPOSE 8080/udp*
1. `FROM` indica la imagen base que utilizarás para construir tu imagen personalizada. Esta opción es obligatoria, y además debe ser la primera instrucción del ***Dockerfile***.  
1. `MAINTAINER` es una valor opcional que te permite indicar quien es el que se encarga de mantener el ***Dockerfile***.  
1. `ONBUILD` te permite indicar un comando que se ejecutará cuando tu imagen sea utilizada para crear otra imagen.  
1. `RUN` ejecuta comandos al construir la imagen y guarda el resultado como una nueva capa.  
1. `USER` define el usuario por defecto del contenedor.  
1. `VOLUME` crea un volumen que es compartido por los diferentes contenedores o con el *host*.  
  ``` dockerfile
      # Declarar /data como punto de montaje de volumen
      VOLUME /data
  ``` 
   - **Ejecuta con un volumen anónimo (por defecto)**. Si inicias el contenedor sin especificar un volumen, Docker crea automáticamente un volumen sin nombre(nombre aleatorio) y copia dentro del volumen el contenido que tiene la carpeta (punto de montaje).  
   - **Ejecuta con un volumen con nombre (recomendado)**. Puedes sobrescribir este comportamiento al iniciar el contenedor usando la bandera `-v` para que el volumen sea fácil de administrar y reutilizar. Si se ejecuta con la bandera `-v` y el volumen no esta creado, se crea automaticamente con el nombre especificado (ej. mi_volumen). Ej. `docker run --name app2 -v mi_volumen:/data mi-contenedor`.  
1. `WORKDIR` Indica el directorio de trabajo donde se ejecutarán los comandos que se indiquen con las directivas `RUN, CMD, ENTRYPOINT, COPY,ADD`.  
1. `SHELL`: cuando necesitas cambiar el intérprete de comandos por defecto que ejecutan las instrucciones `RUN`, `CMD` y `ENTRYPOINT` (en su formato shell). 
  - Por defecto, Docker utiliza `/bin/sh -c` en sistemas Linux.  
    - Ej. `SHELL ["/bin/bash", "-o", "pipefail", "-c"]`, en windows: `SHELL ["powershell", "-Command", "$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`  
  - **No afecta al formato `exec`**: Si escribes tus instrucciones `RUN`, `CMD` o `ENTRYPOINT` como arreglos JSON (ej. `RUN ["echo", "hola"]`), Docker ejecutará el binario directamente y ignorará lo que hayas definido en `SHELL`.
  - Afecta a las sentencias que estan debajo. Se puede usar tantas veces como sea necesario.      

*Syntax* : docker build [OPTIONS] PATH | URL | -   
*Exmaple* :  `docker build -t tagName:latest .` (The dot is the path. It look for a Dockerfile file. It is posible define different path or link)  
`docker build -f Dockerfile-dev -t mi-imagen:dev .`: Construye una imagen desde un dockerfile con nombre diferente. Es necesario pasar la bandera `-f` para especificar el nombre del Dockerfile.  

### Executing multiple command
`ENTRYPOINT ["bash", "./migrate.sh"]` (This command launches a Bash shell and executes the script in the "migrate.sh" file line by line.)  

***

## VOLUME 
`docker volume create mi_volumen`: Crear un volumen  
`docker volume ls`: Listar volumen  
`docker volume inspect mi_volumen` : Inspeccionar un volumen  
`docker volume rm mi_volumen`: Eliminar un volumen  
`docker volume prune`: Eliminar todos los volúmenes no usados  

- `Volúmenes Nombrados`: Se gestionan por Docker, para persistencia de alto nivel (común para base de datos).  
- `Bind Mounts (Montajes de enlace)`: Mapean una carpeta específica del ordenador host al contenedor. Se usa una ruta local (./data) en lugar de un nombre. 
  - El bind mounts lo que hace es reflejar el contenido de la carpeta host en el contenedor, si la carpeta en el contenedor tiene contenido es   


***

## Docker Compose
### The file .yml
``` yml
name: mi-proyecto-personalizado # Nombra el proyecto que agrupa los servicios. Si no se especifica toma el nombre de la carpeta. 
services:
    container1:
        image: atareao/chiquito:composer
        ports:
            - "5000:5000"
    container2:
        image: mariadb
        ports:
            - "3306:3306"
        volumes:
            - ./data:/var/lib/mysql
        environment:
            MYSQL_ROOT_PASSWORD: password 
            
```
**volume** : volume_name:/path/in/container

### Basic command
`docker-compose up`: levanta los contenedores.  
`docker-composer up -d`: hace lo mismo que la instrucción pero en modo desvinculado, detached mode.  
`docker-compose ps`: te permite ver los contenedores que están en funcionamiento.  
`docker compose stop`: es la herramienta encargada de detener los diferentes contenedores, no los borra.   
`docker-composer down`: detiene los contenedores y los borra.  
`docker compose down -v`: elimina los datos persistentes de los volúmenes anonimos.  

***

## Redes
- Los contenedores si no estan en la misma red no se pueden comunicar entre ellos.
- Como buena practica la conexión entre contenedores se debe hacer por nombre-dns (nombre del contenedor). 
Ex.: `docker network ls`  
`docker network inspect bridge`  
`docker network create --driver bridge red1`  
`docker network connect red1 nameContainer`  

`connect`: te permitirá conectar un contenedore a un red.  
`disconnect`: desconecta un contenedor de una red.  
`create`: es el comando que debes utilizar para crear una red.  
`inspect`: te permite obtener información detallada de una red.  
`ls`: es el comando a utilizar para ver las redes que tienes.  
`prune`: es el comando con el que borrará todas las redes que no estés utilizando.  
`rm`: te permite borrar una o mas redes.  

`docker network create mi-red-local`: crea una red.   
`docker network rm name_red`: Borrar el nombre de la red.  

### Tipos de controladores de red en Docker
**driver:** este es el controlador por defecto. Es la mejor solución para conectar contenedores que se encuentran corriendo en el mismo anfitrión.  
**host:** este tipo de controlador elimina el aislamiento entre el contenedor y el anfitrión.  
**overlay:** Permite conectar diferentes contenedores en diferentes nodos.  
**macvila:** permite asingar una dirección MAC a un contenedor.  
**none:** inhabilita todas las redes.  

### DNS
- Alcance por red: Un alias solo funciona dentro de la red donde se configura y permite que el mismo contenedor tenga distintos alias en redes diferentes.  
- Múltiples contenedores: Si varios contenedores comparten el mismo alias, el DNS interno de Docker puede devolver múltiples respuestas sin garantizar a cuál se resolverá.  
- Reemplazo sin cambios: Facilita cambiar o actualizar un contenedor sin modificar la configuración de los clientes que apuntan al alias.  

1. `--network-alias <name-alias>`: Sirve para asignar uno o más nombres DNS adicionales a un contenedor dentro de una red específica.  
  `docker run -d --name app-v2 --network mi-red --network-alias api-service mi-imagen`  
1. En redes existentes (`docker network connect`): Agrega un alias al conectar un contenedor ya en ejecución:  
  `docker network connect --alias api-service mi-red mi-contenedor`  