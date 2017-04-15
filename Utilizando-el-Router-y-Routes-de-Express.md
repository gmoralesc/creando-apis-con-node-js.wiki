Antes de continuar vamos a crear una rama para trabajar:

```
git checkout -b feature/04-using-router-and-routes
```

Como ya vimos anteriormente hemos definido la ruta para la raíz de nuestra API y de la misma manera manera podemos definir todas las rutas que necesitamos para nuestra API, modificamos la definición de la ruta raíz en el archivo `server/index.js` de la siguiente manera:

```javascript
app.get("/api/users", (req, res, next) => {
  logger.info("Get all users");
  res.json({
    "message": "Get all Users"
  });
});
```

El siguiente código funcionará pero de alguna manera no es muy dinámico de hecho si definimos más rutas y por algún motivo deseamos cambiar el prefijo por ejemplo de `/api/` a `/api/v1/` nos tocaria modificar todas las rutas o `/users` a `members` sería lo mismo, por lo cual realizaremos varios cambios importantes:

1. Cambiar el "signature" del middleware utilizado, introduciendo el `route` de express

```javascript
app.route("/api/users")
 .get((req, res, next) => {
    logger.info("Get all users");
    res.json({
      "message": "Get all Users"
    });
});
```

Tenemos un pequeño cambio significativo aquí, al menos a la misma ruta le puede anexar diferentes métodos como: GET, POST, DELETE, etc. Pero aún depende mucho del primer parámetro, el nombre de la ruta.

2. Creamos un directorio que contendrá todos los directorios y archivos relacionados con el API

```
mkdir -p server/api
touch server/api/index.js
```

Editamos el último archivo creado `server/api/index.js` y lo convertimos en un módulo con el siguiente contenido:

```javascript
"use strict";

const router = require("express").Router();
const logger = require("winston");

router.get("/users", (req, res, next) => {
    logger.info("Get all Users");
    res.json({
      "message": "Get all Users"
    });
  });

module.exports = router;
```

Y modificamos el archivo `server/index.js` 

```javascript
"use strict";

const express = require("express");
const morgan = require("morgan");
const logger = require("winston");

const api = require("./api");

const app = express();
// Setup middleware
app.use(morgan("common"));

// Setup router and routes
app.use("/api", api);

...
```

[feature/04-using-router-and-routes - Setting an API mount point and basic router for users](https://github.com/gmoralesc/nodejs/commit/feaa521588a65e4ce52610680de8b4f99cc07f12)

Hemos realizado unos cambios muy importantes, en cuanto a organización, responsabilidad y modularidad:

1. Hemos creado un `Router` para manejar las rutas relacionadas con los `users` independientemente el prefijo que se vaya a utilizar
2. Hemos "montado" en el prefijo `api` todas nuestras rutas creadas hasta al momento lo que permite fácilmente cambiar el prefijo sin tener que modificar ninguna ruta.

Ahora si vamos al navegador a la dirección `localhost:3000/api/users` deberemos obtener el siguiente resultado:

```
{
  "message": "Get all Users"
}
```

Antes de continuar guardamos nuestro progreso:

```
git add .
git commit -m "Setting an API mount point and basic router for users"
```
