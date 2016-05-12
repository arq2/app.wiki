## Datos generales

* Servidor staging: `http://arq2-app-stg.herokuapp.com`
* Servidor producción: `http://arq2-app.herokuapp.com`
* Path: `/api/v1`

### Headers

Al ser esta una API JSON, se requiere del header `Content-Type` para poder funcionar. Su valor debe ser `application/json`.

### Paginación

Todos los recursos que devuelven colecciones están paginados en un objeto con la siguiente estructura:

```
paging: {
  total: x,
  limit: y,
  offset: z
}
```

#### Parámetros

* (opcional) `limit`: Cantidad de registros.
* (opcional) `offset`: Posición en donde se comienza la búsqueda.

## Recursos

### Shops

#### GET shops

* Parámetros:
  * Parámetros de paginación

##### Ejemplo:

* Request: `GET /shops?offset=2&limit=3`
* Request body: `{}`
* Response:
  * Status: `200 OK`
  * Body:
```
{
  "items": [
    {
      "id": "57250eb3ae1ea979c3c59a45"
    },
    {
      "id": "572923d9ae1ea96d4088dc0f"
    }
  ],
  "paging": {
    "offset": 2,
    "limit": 3,
    "total": 4
  }
}
```

#### POST shops

* Parámetros:
  * (obligatorio) `name`
  * (obligatorio) `location`
  * (opcional) `address`
  * (opcional) `latitude`
  * (opcional) `longitude`

##### Ejemplo:

* Request: `POST /shops`
* Request body:
```
{
   "name": "Coto Avellaneda",
   "location": "Avellaneda",
   "address": "Av. Italia 300",
   "latitude": "-34.664883",
   "longitude": "-58.362313"
}
```
* Response:
  * Body: `{}`
  * Status: `201 Created`
  * Headers:
    * `Location: http://localhost:8080/api/v1/shops/5734683d566350569372bb8b`

### Found Prices