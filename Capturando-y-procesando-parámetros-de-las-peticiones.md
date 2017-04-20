Antes de continuar vamos a crear una rama para trabajar:

```
git checkout -b feature/06-handling-params-from-requests
```

Estamos construyendo un API, por lo cual tenemos que trabajar con verbos URL como POST, PUT y DELETE que no lo podemos hacer directamente con el navegador, una herramienta muy recomendada es POSTMAN, la cual ofrece una interfaz gráfica para realizar todos los "requests" y ver los respectivos "responses", pero en este tutorial utilizaremos la línea de comando por estandarización, probemos obtener todos los usuarios:

```
curl http://localhost:3000/api/users/
```

> Se recomienda utilizar otra sesión de la consola ya que _nodemon_ está ejecutándose en la consola actual que tenemos

Si observamos en nuestra consola de _nodemon_ _morgan_ se ha encargado de registrar el acceso a la ruta, lo cual nos será muy útil para ver las peticiones captadas por las rutas.

```
127.0.0.1 - - [15/Apr/2017:17:36:37 +0000] "GET /api/users/ HTTP/1.1" 200 62
```

Modifiquemos la acción en el archivo `server/api/v1/controllers/users.js` de obtener todos los usuarios para que devuelva un array con usuarios de prueba:

```javascript
exports.all = (req, res, next) => {
    res.json([
        { "_id": 1, "name": "Pedro Perez" },
        { "_id": 2, "name": "Juan Perez" }
    ]);
};
```

Nuevamente ejecutamos la petición en la línea de comando:

```
curl http://localhost:3000/api/users/
```

Y en la consola de las peticiones podemos la respuesta (response):

```
[{"_id":1,"name":"Pedro Perez"},{"_id":2,"name":"Juan Perez"}]
```

Mas información:
* [POSTMAN](https://www.getpostman.com/)

### Capturar parametros por la URL

Anteriormente establecimos que la ruta para obtener un usuario tiene el siguiente "signature"

`* /api/users/:id  GET    - READ ONE`

Por lo cual TODO lo que se envíe en la petición después de `/api/users/` quedará almacenado en el parámetro id

Modifiquemos la acción de obtener un usuario en el controlador de usuarios:

```javascript
exports.get = (req, res, next) => {
    logger.info(req.params.id);
    res.json({ "_id": req.params.id });
};
```

Estamos extrayendo el parámetro id de la petición, por defecto express deja todos los parámetros enviados por la URL en un objeto llamado params en el objeto de la petición (req). Ejecutamos la petición

```
curl http://localhost:3000/api/users/1
```

Podemos observar el resultado en nuestra consola de peticiones:

```
{"_id":"1"}
```

### Capturar datos desde formularios u objetos json

En las peticiones los datos enviados por los métodos POST and PUT son enviados en el cuerpo (body) de la petición, por lo tanto no podemos obtenerlos por `req.params` si no por `req.body`, pero antes de hacer la petición modifiquemos la acción de POST del controlador de usuarios:

```javascript
exports.post = (req, res, next) => {
    logger.info(req.body);
    res.json(req.body);
};
```

Ahora vamos a emular enviar datos por el método POST y un objeto json con los datos del usuario:

```
curl http://localhost:3000/api/users --request POST --data '{ "_id": 2, "name": "Pedro Perez" }'
```

> Para emular el envío de datos mediante un formulario en vez de utilizar `--data` y el payload se podría utilizar `--form _id=1 --form "name=Pedro Perez"` 

Lamentablemente no obtenemos la respuesta que deseamos ya que el cuerpo del documento se debe procesar antes, para esto existe un paquete que nos ayudará con esta parte "body parser", instalamos el paquete como una dependencia de nuestro proyecto:

```
npm install body-parser --save
```

Incluimos las funciones de middleware en el archivo de `server/index.js`:

```javascript
...

const logger = require("winston");
const bodyParser = require('body-parser');

const api = require("./api/v1");

const app = express();
// Setup middleware
app.use(morgan("common"));
// parse application/x-www-form-urlencoded 
app.use(bodyParser.urlencoded({ extended: false }));
// parse application/json 
app.use(bodyParser.json());

...

```

Ahora intentamos una vez más:

```
curl http://localhost:3000/api/users --request POST --data '{ "_id": 2, "name": "Pedro Perez" }'
```

Esta vez obtenemos la respuesta que esperábamos ya que "body-parser" se encargó de formatear los parámetros del cuerpo del documento y exponerlo en el objeto `body` en el objeto `req`.

Podemos modificar las otras acciones del controlador de usuarios para al menos retornar los parámetros recibidos:

```javascript
"use strict";

const logger = require("winston");

exports.all = (req, res, next) => {
    res.json([
        { "_id": 1, "name": "Pedro Perez" },
        { "_id": 2, "name": "Juan Perez" }
    ]);
};

exports.post = (req, res, next) => {
    logger.info(req.body);
    let user = req.body;

    res.json(user);
};

exports.get = (req, res, next) => {
    logger.info(req.params.id);
    let id = req.params.id;

    res.json({ "_id": id });
};

exports.put = (req, res, next) => {
    logger.info(req.params.id);
    logger.info(req.body);
    let id = req.params.id;
    let update = req.body;

    res.json(update);
};

exports.delete = (req, res, next) => {
    logger.info(req.params.id);
    let id = req.params.id;

    res.json({ "_id": id });
};
```
[feature/06-handling-params-from-request - Handling params from request - Git Diff](https://github.com/gmoralesc/nodejs/commit/f794495d588cd87d60fccb21f4044b7c8b74e61c)

Antes de continuar guardamos nuestro progreso:

```
git add .
git commit -m "Handling params from request"
```

Mas información:
* [body-parser](https://www.npmjs.com/package/body-parser)

***
Siguiente: [Ejercicio 2 - Layout API para Posts y Categories](Ejercicio-2---Layout-API-para-Posts-y-Categories)
