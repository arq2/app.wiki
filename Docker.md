## Imágenes

Las imágenes están versionadas en este mismo repositorio bajo la carpeta `docker`. Y a su vez, están subidas a DockerHub para que cualquiera pueda descargárselas.

* [arq2ag/ubuntu-java8-maven](https://hub.docker.com/r/arq2ag/ubuntu-java8-maven/): Imagen inicial con Ubuntu 15.10, Java (Oracle) 8 y Maven 3.
* [arq2ag/ubuntu15.10-java8-maven-mongo3.2](https://hub.docker.com/r/arq2ag/ubuntu15.10-java8-maven-mongo3.2/): Imagen intermedia que está basada en la anterior y le agrega MongoDB 3.2
* [arq2ag/mirar-para-cuidar](https://hub.docker.com/r/arq2ag/mirar-para-cuidar/): Imagen inicial con Ubuntu 15.10, Java (Oracle) 8 y Maven 3.

Ejemplo: 

sudo docker build -t my_mongodb .

sudo docker run -name my_first_mdb_instance -i -t my_mongodb

### Imagen de desarrollo

#### Build

```
# root del repo
cd docker/mirar-para-cuidar
docker build -t arq2ag/mirar-para-cuidar --build-arg appversion=0.0.3 .
```

#### Ejecución

```
docker run -i -p 8080:8080 --net=host -t arq2ag/mirar-para-cuidar /bin/bash
```

(lo de `--net=host` no es recomendado pero estamos teniendo este problema: https://github.com/docker/docker/issues/13914)

luego, dentro de la imagen ejecutar:

```
mongod & # para una instancia
/etc/init.d/newrelic-sysmond start # new relic
java -jar /app-jar-with-dependencies.jar
(in progress) java -Dnewrelic.environment=test -javaagent:/path/a/newrelic/newrelic.jar -jar /app-jar-with-dependencies.jar
```

### MongoDB con Replica Set

```
$ mkdir -p /data/db/rs0/mongo1/ && mkdir -p /data/db/rs0/mongo2/ && mkdir -p /data/db/rs0/mongo3/
$ mongod --port 27017 --dbpath /data/db/rs0/mongo1/ --replSet rs0 --logpath /var/log/mongodb/mongo1.log &
$ mongod --port 27018 --dbpath /data/db/rs0/mongo2/ --replSet rs0 --logpath /var/log/mongodb/mongo2.log &
$ mongod --port 27019 --dbpath /data/db/rs0/mongo3/ --replSet rs0 --logpath /var/log/mongodb/mongo3.log &
$ mongo --port 27017
> rs.initiate({_id:"rs0", members: [{"_id":1, "host":"localhost:27017"}, {"_id":2, "host":"localhost:27018"}, {"_id":3, "host":"localhost:27019"}]})
> exit
```
```