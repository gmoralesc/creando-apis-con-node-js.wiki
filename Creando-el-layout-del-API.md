Antes de continuar vamos a crear una rama para trabajar:

```
git checkout -b feature/05-create-api-layout
```

Hasta el momento hemos organizado un poco mejor nuestra API, pero no es suficiente ya que la ruta de `/users` y todas las que creemos a partir de allí están nuevamente atadas al prefijo, por lo tanto una buena práctica es crear un módulo de rutas por cada entidad en este caso `users`.

Creamos el directorio y archivo correspondiente:

```
mkdir -p server/api/v1/routes
touch server/api/v1/routes/users.js
```

Y copiamos el contenido de `server/api/v1/index.js` a el nuevo archivo creado `server/api/v1/routes/users.js` pero con un ligero cambio, reemplazar el punto de montaje de `/users` a `/`

```javascript
"use strict";

const router = require("express").Router();
const logger = require("winston");

router.get("/", (req, res, next) => {
    logger.info("Get all users");
    res.json({
      "message": "Get all Users"
    });
  });

module.exports = router;
```

Ahora reescribimos nuestro archivo principal del API (`server/api/v1/index.js`) y establecemos el punto de montaje para la ruta de `/users` 

```javascript
"use strict";

const router = require("express").Router();

const usersRoutes = require("./routes/users");

router.use("/users", usersRoutes);

module.exports = router;
```

Aquí hemos llegado a una granularidad de los montajes de las rutas y estas son independientes de sus puntos de montaje, por ejemplo si el dia de mañana deseamos cambiar `/users` por `/members` sencillamente lo hacemos en el archivo principal del API y las rutas seguirán funcionando sin ningún problema.

Aunque no lo creas todavía no es suficiente, podemos llegar a un nivel de granularidad aún mayor, enfoquémonos ahora en la entidad de `users`, nuevamente apliquemos lo que hicimos con el punto de montaje del API cambiamos los puntos de montaje por rutas en el archivo `server/api/routes/users.js` de la siguiente manera:

```javascript
"use strict";

const router = require("express").Router();
const logger = require("winston");

router.route("/")
    .get((req, res, next) => {});
    .post((req, res, next) => {});

module.exports = router;
```

Como podemos observar sobre una misma ruta podemos adjuntar diferentes verbos (GET y POST) y hemos reducido el "middleware" a su mínima expresión. A continuación establezcamos el layout del API para la entidad de `users`, sus respectivas y los verbos asociados, modificamos el archivo `server/api/v1/routes/users.js`

```javascript
"use strict";

const router = require("express").Router();

/*
 * /api/users/     GET    - READ ALL
 * /api/users/     POST   - CREATE
 * /api/users/:id  GET    - READ ONE
 * /api/users/:id  PUT    - UPDATE
 * /api/users/:id  DELETE - DELETE
 */

router.route("/")
    .get((req, res, next) => {})
    .post((req, res, next) => {});

router.route("/:id")
    .get((req, res, next) => {})
    .put((req, res, next) => {})
    .delete((req, res, next) => {});

module.exports = router;
```

Ahora nuestras rutas para la entidad `users` estan completan, pero nos falta un paso final para terminar de organizar los middlewares asociados a estas. Vamos a introducir un término conceptual que es el controlador, el cual contendrá las acciones asociadas a cada verbo de la ruta.

Creamos el modulo:

```
mkdir -p server/api/v1/controllers/
touch server/api/v1/controllers/users.js
```

Y colocamos el siguiente contenido en el archivo creado previamente:

```javascript
"use strict";

const logger = require("winston");

exports.all = (req, res, next) => {
    res.json({});
};

exports.post = (req, res, next) => {
    res.json({});
};

exports.get = (req, res, next) => {
    res.json({});
};

exports.put = (req, res, next) => {
    res.json({});
};

exports.delete = (req, res, next) => {
    res.json({});
};
```

Podemos notar varias cosas:

* Las acciones no necesariamente se deben llamar como los verbos, por ejemplo `all` la utilizaremos cuando hagamos un GET a la raíz de la entidad users, algo asi como: Obtener todos los usuarios.
* Estamos utilizando "named exports" para exportar individualmente cada una de las acciones
* Estamos dejando una respuesta genérica en cada acción que es un objeto JSON vacío.  

Finalmente modificamos las siguientes líneas el archivo de montaje de las rutas de la entidad `users` (`server/api/v1/routes/users.js`) asociando cada acción de nuestro controlador al respectivo, e inclusive si fuese el caso pudiéramos utilizar la misma acción para diferentes verbos en diferentes rutas: 

```javascript
...

const controller = require("./../controllers/users");

...

router.route("/")
    .get(controller.all)
    .post(controller.post);

router.route("/:id")
    .get(controller.get)
    .put(controller.put)
    .delete(controller.delete);

...
```

[feature/05-create-api-layout - Create API layout for Users - Git Diff](https://github.com/gmoralesc/nodejs/commit/0c35c75f23804a574dfd021244219ee2812be789)

Antes de continuar guardamos nuestro progreso:

```
git add .
git commit -m "Create API layout for Users"
```

De las misma manera duplicamos este layout para nuestras otras dos entidades: `posts` and `categories`, editando los respectivos enlaces en los archivos de ruta. Resultando la siguiente estructura de directorio API:

```
api/
  v1/
    controllers/
      categories.js
      posts.js
      users.js
    routes/
      categories.js
      posts.js
      users.js
```

Finalmente editamos el archivo de montaje de nuestro API (`server/api/v1/index.js`) de la siguiente manera:

```javascript
"use strict";

const router = require("express").Router();

const categoriesRoutes = require("./routes/categories");
const postsRoutes = require("./routes/posts");
const usersRoutes = require("./routes/users");

router.use("/categories", categoriesRoutes);
router.use("/posts", postsRoutes);
router.use("/users", usersRoutes);

module.exports = router;
```

[feature/05-create-api-layout - Create API layout for Categories and Posts - Git Diff](https://github.com/gmoralesc/nodejs/commit/8861972de73d9c859c361da0707746a0de24989c)

Antes de continuar guardamos nuestro progreso:

```
git add .
git commit -m "Create API layout for Categories and Posts"
```

***
Siguiente: [Capturando y procesando parámetros de las peticiones](Capturando-y-procesando-parámetros-de-las-peticiones)