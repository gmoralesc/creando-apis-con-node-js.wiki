Mongoose tiene muchas utilidades, una de las más importantes son los "Schemas" pues permiten definir una estructura de datos que a su vez será almacenada en la base de datos, por lo tanto procedemos a crear nuestro directorio y primer "Schema":

```
mkdir -p /server/api/v1/schemas
touch server/api/v1/schemas/users.js
```

Colocamos el siguiente contenido dentro del archivo creado:

```javascript
"use strict";

const mongoose = require("mongoose");
const Schema = mongoose.Schema;

const UserSchema = new Schema({
    firstname: {
        type: String,
        required: true
    },
    lastname: {
        type: String,
        required: true
    }
}, {
    timestamps: true
});

module.exports = mongoose.model("user", UserSchema);
```

[feature/07-using-mongoose - Add Schema for users - Git Diff](https://github.com/gmoralesc/nodejs/commit/a497b7c398e7824f258d65387ca3e2cb11ddceb1)

Hemos creado un nuevo schema con las propiedades necesarios, definiendo a su vez el tipo y las propiedades, adicionalmente hemos definido una propiedad de `timestamps` que automáticamente creará las propiedades `createdAt` y `updatedAt` para actualizar las fechas en que estas operaciones se den respectivamente. Finalmente exportamos el modelo nombrado `user` basado en el Schema creado.

Antes de continuar guardamos nuestro progreso:

```
git add .
git commit -m "Create Schema for users"
```

Mas información:
* [Mongoose Schemas](http://mongoosejs.com/docs/guide.html)

### Creando objetos en la base de datos

Una vez definido el Schema procedemos a utilizarlo en nuestro controlador (`server/api/v1/controllers/users.js`) y modificamos nuestra acción de post:

```javascript
...

const logger = require("winston");

const User = require("./../schemas/users");

...

exports.post = (req, res, next) => {
    let body = req.body;
    // Sanatize input

    let newUser = new User(body);
    newUser.save( (err, user) => {
        if (err) {
            next(new Error(err));
        }else{
            res.json(user);
        }
    });
};

...
```

[feature/07-using-mongoose - Create and read all users - Git Diff](https://github.com/gmoralesc/nodejs/commit/5ff376bd66efe2ad2e071307c45a05dcfe682b70)

En el código anterior tenemos los siguientes pasos:

1. Creamos nuestro nuevo objeto a partir del "payload" que recibimos en la petición (req); una cosa a tener en cuenta es el saneamiento de los datos antes de pasarlos directamente a la base de datos, lo cual veremos mas adelante. 

2. Invocamos la función `save`, la cual tiene un "callback" que tiene como "signature" el primer argumento el objeto de error (así como los métodos de _Node JS_) y luego el argumento `user` que recibimos el objeto creado de la base de datos, es importante resaltar que este "callback" es un método asíncrono.

3. En el momento que se realice el llamado del callback lo primero que se comprueba si hay algún error, si es así llamamos a la función `next` con el error recibido. Si no devolvemos en el objeto de respuesta el usuario creado.

### Leyendo objetos de la base de datos

Modificamos ahora la función de `all` en nuestro controlador para obtener todos los usuarios guardados en la base de datos:

```javascript
exports.all = (req, res, next) => {
    User.find( (err, users) => {
        if (err) {
            next(new Error(err));
        }else{
            res.json(users);
        }
    });
};
```

Esta vez utilizamos la función `find`.

Antes de continuar guardamos nuestro progreso:

```
git add .
git commit -m "Create and read all users"
```

***
Siguiente: [Cambiando callbacks por Promesas](Cambiando-callbacks-por-Promesas)