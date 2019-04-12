##Paso 1 — Instalación de Docker
El paquete de instalación de Docker disponible en el repositorio oficial de Ubuntu 16.04 puede no ser la última versión. Para obtener la última y mejor versión, instale Docker desde el repositorio oficial de Docker. Esta sección le muestra cómo hacerlo.

Pero primero, vamos a actualizar la base de datos de paquetes:

```
sudo apt-get update

```

Ahora vamos a instalar Docker. Agregue la clave GPG para el repositorio oficial de Docker al sistema:

```
sudo apt-key adv --keyserver hkp://p80.pool.sks-keyservers.net:80 --recv-keys 58118E89F3A912897C070ADBF76221572C52609D

```

Agregue el repositorio Docker a fuentes APT:

```
sudo apt-add-repository 'deb https://apt.dockerproject.org/repo ubuntu-xenial main'

```

Actualice la base de datos de paquetes, con los paquetes Docker desde el repositorio recién agregado:

```
sudo apt-get update

```

Asegúrese de que está a punto de instalar desde el repositorio de Docker en lugar del repositorio predeterminado de Ubuntu 16.04:

```
apt-cache policy docker-engine

```

Debería ver una salida similar a la siguiente:

```
Output of apt-cache policy docker-engine
docker-engine:
  Installed: (none)
  Candidate: 1.11.1-0~xenial
  Version table:
     1.11.1-0~xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
     1.11.0-0~xenial 500
        500 https://apt.dockerproject.org/repo ubuntu-xenial/main amd64 Packages
```
        
Observe que docker-engine no está instalado, pero el candidato para la instalación es del repositorio de Docker para Ubuntu 16.04. El número de versión de docker-engine puede ser diferente.

Por último, instale Docker:

```
sudo apt-get install -y docker-engine

```

Docker ahora debe estar instalado, el daemon iniciado, y el proceso habilitado para iniciar en el arranque. Compruebe que se está ejecutando:

```
sudo systemctl status docker

```

La salida debe ser similar a la siguiente, mostrando que el servicio está activo y en ejecución:

```
Output
● docker.service - Docker Application Container Engine
   Loaded: loaded (/lib/systemd/system/docker.service; enabled; vendor preset: enabled)
   Active: active (running) since Sun 2016-05-01 06:53:52 CDT; 1 weeks 3 days ago
     Docs: https://docs.docker.com
 Main PID: 749 (docker)
 
```
 
La instalación de Docker ahora le ofrece no sólo el servicio Docker (daemon), sino también la utilidad de línea de comandos docker o el cliente Docker. Exploraremos cómo utilizar el comando docker más adelante en este tutorial.

##Paso 2 — Ejecutar el Comando Docker Sin Sudo (Opcional)

De forma predeterminada, ejecutar el comando docker requiere privilegios de root, es decir, tiene que prefijar el comando con sudo. También puede ser ejecutado por un usuario en el grupo docker, que se crea automáticamente durante la instalación de Docker. Si intenta ejecutar el comando docker sin prefijarlo con sudo o sin estar en el grupo docker, obtendrá una salida como esta:

```
Output
docker: Cannot connect to the Docker daemon. Is the docker daemon running on this host?.
See 'docker run --help'.
```

Si desea evitar escribir sudo cada vez que ejecute el comando docker, añada su nombre de usuario al grupo docker:

```
sudo usermod -aG docker $(whoami)
```

Deberá cerrar la sesión del Droplet y regresar como el mismo usuario para habilitar este cambio.

Si necesita agregar un usuario al grupo docker en el que no ha iniciado sesión, declare explícitamente el nombre de usuario utilizando:

```
sudo usermod -aG docker username
```

El resto de este artículo asume que está ejecutando el comando docker como un usuario en el grupo de usuario docker. Si opta por no hacerlo, por favor agregue los comandos con sudo.
