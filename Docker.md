## Imágenes

Las imágenes están versionadas en este mismo repositorio bajo la carpeta `docker`. Y a su vez, están subidas a DockerHub para que cualquiera pueda descargárselas.

* [arq2ag/ubuntu-java8-maven](https://hub.docker.com/r/arq2ag/ubuntu-java8-maven/): Imagen inicial con Ubuntu 15.10, Java (Oracle) 8 y Maven 3.
* [arq2ag/ubuntu15.10-java8-maven-mongo3.2](https://hub.docker.com/r/arq2ag/ubuntu15.10-java8-maven-mongo3.2/): Imagen intermedia que está basada en la anterior y le agrega MongoDB 3.2
* [arq2ag/mirar-para-cuidar](https://hub.docker.com/r/arq2ag/mirar-para-cuidar/): Imagen inicial con Ubuntu 15.10, Java (Oracle) 8 y Maven 3.


Ejemplo: 

sudo docker build -t my_mongodb .

sudo docker run -name my_first_mdb_instance -i -t my_mongodb
