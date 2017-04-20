Hasta el momento los objetos se guardan y podemos leerlos de la base de datos sin problemas, pero si observamos la consola podremos ver que `mongoose` nos arroja el siguiente: 

`Deprecation Warning: Mongoose: mpromise (mongoose's default promise library) is deprecated, plug in your own promise library instead: http://mongoosejs.com/docs/promises.html`. 

Esto quiere decir que en versiones futuras de Mongoose debemos utilizar nuestra propia librería de Promesas o utilizar la libreria de Promesas global si esta disponible en la versión que estamos utilizando en el proyecto de _Node JS_. 

Tomaremos la primer opción, una librería muy recomendada es "Blue Bird", procedemos a instalarla como dependencia de nuestro proyecto:

```
npm install bluebird --save
```

Ahora editamos nuestro archivo del servidor (`server/index.js`) y seguimos las instrucciones como no los indica la página de mongoose:

```javascript
...
const bluebird = require('bluebird');

const config = require("./config");
const api = require("./api/v1");

// Use bluebird
mongoose.Promise = bluebird;
// Connect to database
mongoose.connect(config.db.url);

...
```

Ahora vamos a cambiar el patrón con que ejecutamos las funciones de _Node JS_, para esto editaremos las dos acciones que llevamos en nuestro controlador de usuarios (`server/api/v1/controllers/users.js)`:

```javascript
...

exports.all = (req, res, next) => {
    User.find()
        .then( users => {
            res.json(users);
        })
        .catch( err => {
            next(new Error(err));
        });
};

exports.post = (req, res, next) => {
     let body = req.body;
    // Sanatize input

    let newUser = new User(body);
    newUser.save()
        .then( user => {
            res.json(user);
        })
        .catch( err => {
            next(new Error(err));
        });
};

...
```

Podemos observar un cambio sustancial en el patrón como escribimos las respuestas de las funciones de `mongoose` ya que son promesas y en caso de que la promesa se resuelva (fullfiled) este ingresará automáticamente a la sentencia de `then` por el contrario si la promesa no se resuelve (rejected) ingresará a la sentencia de `catch`. En esencia es lo mismo pero es una manera más sencilla y estandarizada de escribir la respuesta con el patrón de promesas.

[feature/07-using-mongoose - Add bluebird and use promise pattern - Git Diff](https://github.com/gmoralesc/nodejs/commit/25b94ffbf8b79acc5e74135a675947aebcd2e556)

Antes de continuar guardamos nuestro trabajo:

```
git add .
git commit -m "Add bluebird and use promise pattern"
```

Mas información:
* [Promises/A+ conformant promises](https://promisesaplus.com/)
* [Mongoose Promises](http://mongoosejs.com/docs/promises.html)

***
Siguiente: [Procesando parámetros comunes con middleware](Procesando-parametros-comunes-con-middleware)
