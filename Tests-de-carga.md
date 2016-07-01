## Herramientas utilizadas

* [Gatling](http://gatling.io/#/)
* [Plugin de Gatling para Maven](http://gatling.io/docs/2.1.6/extensions/maven_plugin.html) - [proyecto de referencia](https://github.com/gatling/gatling-maven-plugin-demo)

## Casos de prueba

### Buscar shops, crear uno nuevo y agregar precios

#### Descripción

Un usuario busca shops (con paginación chica - 5 elementos), luego crea uno, y carga 4 precios a ese shop.

#### Pasos para ejecutar

1. Asegurarse que el jar esté compilado en su última versión: `mvn clean package`
1. Levantar el server localmente: `heroku local`. Si se desea correr contra la instancia de Docker, no ejecutar esta imagen, sino levantar la imagen tal como lo menciona el artículo de Docker en esta wiki.
1. Correr gatling para esa simulación: `mvn gatling:execute -Dgatling.simulationClass=ar.edu.unq.arq2.api.CrearUnShopYAgregarPrecios`
1. Abrir los resultados de gatling en el browser (dentro de la carpeta `target` se van agregando los resultados de cada simulación)