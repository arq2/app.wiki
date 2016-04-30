1. Asegurarse que se puede conectar con ssh al repo github: `ssh -T git@github.com`
1. Pararse en el branch master con los últimos cambios
1. Ejecutar `mvn release:prepare`. Si algo sale mal, ejecutar `mvn release:rollback`, si ya se creó el tag en Git debe borrarse con el comando `git tag -d <release-tag>` donde `release-tag` es el generado por maven (por ejemplo `app-0.0.1`)