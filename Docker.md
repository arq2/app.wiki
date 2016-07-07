## Imágenes

Las imágenes están versionadas en este mismo repositorio bajo la carpeta `docker`. Y a su vez, están subidas a DockerHub para que cualquiera pueda descargárselas.

* [arq2ag/ubuntu-java8-maven](https://hub.docker.com/r/arq2ag/ubuntu-java8-maven/): Imagen inicial con Ubuntu 15.10, Java (Oracle) 8 y Maven 3.
* [arq2ag/ubuntu15.10-java8-maven-mongo3.2](https://hub.docker.com/r/arq2ag/ubuntu15.10-java8-maven-mongo3.2/): Imagen intermedia que está basada en la anterior y le agrega MongoDB 3.2
* [arq2ag/mirar-para-cuidar](https://hub.docker.com/r/arq2ag/mirar-para-cuidar/): Imagen inicial con Ubuntu 15.10, Java (Oracle) 8 y Maven 3.

Ejemplo: 

sudo docker build -t my_mongodb .

sudo docker run -name my_first_mdb_instance -i -t my_mongodb

### Imágenes de desarrollo

#### Build

##### Imagen de aplicación
```
# root del repo
cd docker/mirar-para-cuidar-app
docker build -t arq2ag/mirar-para-cuidar-app --build-arg appversion=0.0.7 .
```

##### Imagen de MongoDB
```
# root del repo
cd docker/mirar-para-cuidar-mongo
docker build -t arq2ag/mirar-para-cuidar-mongo .
```

#### Ejecución

* Un solo CPU: `docker run -i --cpuset-cpus="0" -p 8080:8080 --net=host -t arq2ag/mirar-para-cuidar-app /bin/bash`
* Dos CPUs: `docker run -i --cpuset-cpus="0-1" -p 8080:8080 --net=host -t arq2ag/mirar-para-cuidar-app /bin/bash`

(lo de `--net=host` no es recomendado pero estamos teniendo este problema: https://github.com/docker/docker/issues/13914)

luego, dentro de cada imagen se pueden ejecutar los scripts para levantar los nodos:

* MongoDB:
  * Standalone: `./mongo-run-standalone.sh`
  * Réplica Master+Slave, nodo master: `./mongo-run-master-1.sh`
  * Réplica Master+Slave, nodo slave: `./mongo-run-slave-1.sh`
  * Réplica Master+2*Slave, nodo master: `./mongo-run-master-2.sh`
  * Réplica Master+2*Slave, nodo slave: `./mongo-run-slave-2.sh`
* Aplicación:
  * Para conectarse al MongoDB standalone: `./app-run.sh`
  * Para conectarse al MongoDB Master+Slave: `./app-run-rs1.sh`
  * Para conectarse al MongoDB Master+2*Slave: `./app-run-rs2.sh`

#### New Relic

Los nodos cuando corren dentro de Docker, se reportan con el nombre de aplicación `arq2-app-docker`.