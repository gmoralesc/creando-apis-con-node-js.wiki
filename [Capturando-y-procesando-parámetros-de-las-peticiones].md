Antes de continuar vamos a crear una rama para trabajar:

```
git checkout -b feature/06-handling-params-from-requests
```

Estamos construyendo un API, por lo cual tenemos que trabajar con verbos URL como POST, PUT y DELETE que no lo podemos hacer directamente con el navegador, una herramienta muy recomendada es POSTMAN, la cual ofrece una interfaz gráfica para realizar todos los "requests" y ver los respectivos "responses", pero en este tutorial utilizaremos la línea de comando por estandarización, probemos obtener todos los usuarios:

```
curl http://localhost:3000/api/users/
```

> Se recomienda utilizar otra sesión de la consola ya que _nodemon_ está ejecutándose en la consola actual que tenemos

Si observamos en nuestra consola de nodemon, _morgan_ se ha encargado de registrar el acceso a la ruta, lo cual nos será muy útil para ver las peticiones captadas por las rutas.

```
127.0.0.1 - - [15/Apr/2017:17:36:37 +0000] "GET /api/users/ HTTP/1.1" 200 62
```

Modifiquemos la acción de obtener todos los usuarios para que devuelva un array con usuarios de prueba:

```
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

Podemos observar en nuestra consola de _nodemon_ el resultado.

Mas información:
* [POSTMAN](https://www.getpostman.com/)

### Capturar parametros por la URL

Anteriormente establecimos que la ruta para obtener un usuario tiene el siguiente "signature"

`* /api/users/:id  GET    - READ ONE`

Por lo cual TODO lo que se envíe en la petición después de `/api/users/` quedará almacenado en el parámetro id

```
curl http://localhost:3000/api/users/
```


exports.get = (req, res, next) => {
    logger.info(req.params.id);
    res.json({ "_id": req.params.id });
};

curl http://localhost:3000/api/users --data '{ "id": 1, "name": "Pedro Perez" }'

exports.post = (req, res, next) => {
    logger.info(req.body);
    res.json(req.body);
};

npm install body-parser

const bodyParser = require('body-parser');

// parse application/x-www-form-urlencoded 
app.use(bodyParser.urlencoded({ extended: false }));
// parse application/json 
app.use(bodyParser.json());

curl http://localhost:3000/api/users --data '{ "id": 1, "name": "Pedro Perez" }'

exports.all = (req, res, next) => {
    res.json([
        { "_id": 1, "name": "Pedro Perez" },
        { "_id": 2, "name": "Juan Perez" }
    ]);
};


https://www.npmjs.com/package/body-parser
