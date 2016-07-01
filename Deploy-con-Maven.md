## Lo que hace el script

* Genera un tag en el repo Git.
* Sube los últimos cambios a github.
* Publica el artefacto en Bintray
* Deja los commits listos para pushear

## Pasos

1. Crear una versión dentro del paquete que queremos deployar en [Bintray](https://bintray.com/arq2ag/maven/app/view). El nombre debe coincidir con el nombre que se va a generar desde el POM (por ejemplo, si en el POM tenemos `2.1.4-SNAPSHOT` el nombre que tenemos que elegir es `2.1.4`)
1. Asegurarse que se puede conectar con ssh al repo github: `ssh -T git@github.com`
1. Pararse en el branch master con los últimos cambios y nada sin commitear.
1. Ejecutar `mvn release:prepare -DskipIntegrationTests`. Si algo sale mal, ejecutar `mvn release:rollback`, si ya se creó el tag en Git debe borrarse con el comando `git tag -d <release-tag>` donde `release-tag` es el generado por maven (por ejemplo `app-0.0.1`)
1. Ejecutar `mvn release:perform -DskipIntegrationTests`