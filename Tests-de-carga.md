## Herramientas utilizadas

* [Gatling](http://gatling.io/#/)
* [Plugin de Gatling para Maven](http://gatling.io/docs/2.1.6/extensions/maven_plugin.html) - [proyecto de referencia](https://github.com/gatling/gatling-maven-plugin-demo)

Hay un profile de Maven (llamado `loadtest`) específico para correr los tests de Gatling, porque de otra manera intervenía en el ciclo regular de Maven, y se corría en momentos inesperados, como por ejemplo en el deploy.

## Casos de prueba

### Buscar shops, crear uno nuevo y agregar precios

#### Descripción

Un usuario busca shops (con paginación chica - 5 elementos), luego crea uno, y carga 4 precios a ese shop.

Con estas acciones por usuario, el test continúa de la siguiente manera:

- 10 usuarios se conectan inicialmente
- durante 5 segundos se agregan 10 usuarios (período de ramp up)
- cada 1 segundo, durante 15 segundos, se agregan de a 20 usuarios

#### Pasos para ejecutar

1. Asegurarse que el jar esté compilado en su última versión: `mvn clean package`
1. Levantar el server localmente: `heroku local`. Si se desea correr contra la instancia de Docker, no ejecutar esta imagen, sino levantar la imagen tal como lo menciona el artículo de Docker en esta wiki.
1. Correr gatling para esa simulación: `mvn gatling:execute -Dloadtest=true`
1. Abrir los resultados de gatling en el browser (dentro de la carpeta `target` se van agregando los resultados de cada simulación)