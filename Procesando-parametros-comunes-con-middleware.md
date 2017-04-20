Una vez hemos creado y leemos objetos de la base de datos, ahora es la oportunidad para buscar uno basado en el `id` y devolver la función asociada a este.

Vamos a editar la acción de `get` de nuestro controlador de usuarios (`server/api/v1/controllers/users.js`), nuevamente no validamos los datos por ahora.


```javascript
...

exports.get = (req, res, next) => {
    const id = req.params.id;
    // Sanatize input

    User.findById(id)
        .then( user => {
            if (user) {
                res.json(user);
            } else {
                res.json({
                    "message": "User not found"
                });
            }
        })
        .catch( err => {
            next(new Error(err));
        });
};

...
```

Podemos observar que esta vez utilizamos la función `findById` de Mongoose que es una abreviatura específica de la función `find` antes utilizada, pero en esencia es lo mismo que habíamos hecho antes con las funciones de Mongoose, siguen el mismo patrón de las promesas. 

Ahora editamos nuestra acción `put` para actualizar un usuario:

```javascript

...

exports.put = (req, res, next) => {
    const id = req.params.id;
    const body = req.body;

    //Sanatize input 
    User.findById(id)
        .then( user => {
            if (user) {
                user = _.merge(user, body);
                return user.save();
            } else {
                res.json({
                    "message": "User not found"
                });
            }
        })
        .then( updated => {
            res.json(updated);
        })
        .catch( err => {
            next(new Error(err));
        });
};

...

```

Estoy seguro que lo pudieron notar, estamos repitiendo mucho código, cierto?. Las mismas operaciones para encontrar el usuario la estamos realizando tanto en el `get` como en el `put` solo que en este ùltimo hacemos una operación adicional.

Lo otro curioso es la línea `return user.save();` lo que esto hace es devolver una promesa y así poder capturar el resultado con el siguiente `.then` anidado, y un solo catch para cualquier error de las dos promesas, esto es lo bueno del patrón de Promesas.

Para solucionar esto Express tiene un middleware para procesar los parámetros y pasar la función al siguiente middleware, para esto primero editamos el archivo de rutas de usuarios ('server/api/v1/routes/users.js`) y añadimos la siguiente línea:

```javascript
...

router.param("id", controller.params);

router.route("/")
    .get(controller.all)
    .post(controller.post);

...
```

Le estamos diciendo con esto que cuando existe el parámetro `id` en la ruta actual llame a una función del controlador llamada `params` el cual creamos a continuación en nuestro archivo de acción del controlador de usuarios:

```javascript
...

const User = require("./../schemas/users");

exports.params = (req, res, next, id) => {
    User.findById(id)
        .then( user => {
            if (user) {
                req.user = user;
                next();
            } else {
                res.json({
                    "message": "User not found"
                });
            }
        })
        .catch( err => {
            next(new Error(err));
        });
};

...
```

Aquí podemos observar que tomamos las mismas líneas de código de la acción `get` pero con dos grandes cambios:

1. Guardamos en el mismo objeto de la petición (req) el usuario encontrado `req.user = user`.
2. Llamamos a la función `next()` para que el próximo middleware en la cadena siga procesando esta petición.
3. Si no existe ningún usuario con ese `id` mandamos un mensaje de respuesta y el flujo termina pues estamos dando respuesta (res) a la petición.
4. Si existe algún error invocamos a la función `next()` pero esta vez con el parámetro de error para que sea procesado exclusivamente por nuestro middleware de manejo de errores.

Procedemos a modificar nuestra acción de `get` nuevamente ya que cuando llegue a este middleware el usuario estará en el objeto de la petición (req):

```javascript
...

exports.get = (req, res, next) => {
    const user = req.user;
    res.json(user);
};

...
```

Lo mismo hacemos con nuestra acción de `put` y solo dejamos el código pertinente a esta acción. 

Esta vez vamos a utilizar una librería muy famosa llamada "lodash" que tiene una gran cantidad de utilidades y una de ellas es el "merge" que permite mezclar dos objetos, procedemos a instalar la librería:

```
npm install lodash --save
```

Incluimos la librería y editamos finalmente la acción de `put`:

```javascript
"use strict";

const logger = require("winston");
const _ = require("lodash");

...

exports.put = (req, res, next) => {
    const body = req.body;
    //Sanatize input 
    
    const user = _.merge(req.user, body);

    user.save()
        .then( updated => {
            res.json(updated);
        })
        .catch( err => {
            next(new Error(err));
        });
};

...
```

Finalmente aprovechamos el procesamiento del usuario y creamos nuestra acción de `delete`:

```javascript
exports.delete = (req, res, next) => {
    const user = req.user;
    
    user.remove()
        .then(removed => {
            res.json(removed);
        })
        .catch( err => {
            next(err);
        });
};
```

[feature/07-using-mongoose - Process id param and update CRUD for users - Git Diff](https://github.com/gmoralesc/nodejs/commit/c1ccdc1ed3e462f3870f1682e712ac93ba03b6f6)

Con esto hemos terminado nuestra operaciones básicas de CRUD para nuestros usuarios.

Antes de continuar guardamos nuestro progreso:

```
git add .
git commit -m "Process id param and update CRUD for users"
```

Mas información:
* [Lodash](https://lodash.com/)

***
Siguiente: [Ejercicio 3 - CRUD para Posts y Categories](Ejercicio-3---CRUD-para-Posts-y-Categories)
