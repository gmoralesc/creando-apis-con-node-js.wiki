Antes de continuar vamos a crear una rama para trabajar:

```
git checkout -b feature/03-handle-errors-and-logs
```

Hasta el momento la única "Ruta" que tenemos configurada en nuestro proyecto con `express` es `/` (La raíz del proyecto) y con el método GET, ¿Pero qué sucede si tratamos de acceder otra ruta?. Pues no existe ningún "Middleware" que la procese y terminará en un error.

Si vamos al navegador y tratamos de acceder a una ruta como `localhost:3000/users` obtendremos un resultado generico como:
`Cannot GET /users` y un código HTTP 404, pero nosotros podemos controlar esto. Primero analizemos el fragmento de código que define la ruta:

```javascript
app.get('/', (req, res) => {
  res.send('Hello World\n');
});
```

1. La aplicación (app) va a adjuntar una función "callback" cuando se realice una petición con el método GET a la ruta (route) `/`
2. Esta función "callback" del codigo anterior recibe 2 argumentos (de hecho son 3): el objeto de la petición (request) abreviado `req` y el objeto de la respuesta (response) abreviado `res`
3. Una vez se cumplen los criterios establecidos en la aplicación la función de "callback" es ejecutada de hecho esta función en express es un "middleware" (La cual definimos más adelante)
4. Una vez se enviada la respuesta por parte del servidor (`res.send("Hello world")`) el flujo se detiene y no son invocadas más llamados.

### Express Middleware

"Las funciones de middleware son funciones que tienen acceso al objeto de solicitud (req), al objeto de respuesta (res) y a la siguiente función de middleware en el ciclo de solicitud/respuestas de la aplicación. La siguiente función de middleware se denota normalmente con una variable denominada next."

(Tomado de [Utilización de middleware](http://expressjs.com/es/guide/using-middleware.html))

Esto quiere decir que nuestro "callback" en realidad es una función middleware y el "signature" de esta función debe ser:

```javascript
app.get('/', (req, res, next) => {
  res.send('Hello World\n');
});
```

Dónde `next` es otra función que al invocarla permite que el flujo de llamados de las funciones middleware continue. 

Esto quiere decir que podemos agregar otro middleware al final del flujo para capturar si la ruta no fue procesada por ningún middleware definido anteriormente. Modificamos el archivo `server/index.js` de la siguiente manera:

```javascript
"use strict";

const express = require('express');
const app = express();

app.get('/', (req, res, next) => {
  res.send('Hello World\n');
});

app.use( (req, res, next) => {
  res.status(404);
  res.json({
    "error": "Error. Route not found"
  });
});

module.exports = app;
```

Nótese varias cosas importantes en el fragmento de código anterior:

1. Se ha agregado la función next al middleware de la ruta raíz
2. Le hemos indicado a la aplicación (app) utilizar un middleware y podemos saberlo por el "signature" que tienen los middleware en express
3. Estamos estableciendo el código de la respuesta con `res.status(404)` al equivalente a una página no encontrada.
4. Estamos respondiendo explícitamente un objeto tipo `json` sin necesidad de establecer el `Content-Type`, pues express lo hace automáticamente por nosotros.

Ahora si vamos nuevamente al navegador e invocamos nuevamente la ruta `localhost:3000/users` obtendremos el mensaje que establecimos en el "middleware" de fallback que colocamos al final de la definición de rutas y con el código 404 el cual sigue siendo el adecuado:

```json
{
  "error": "Error. Route not found"
}
```

### Manejo de errores

500 Message - Error
Log Router (Morgan) and Logger (Winston)

Mas información:
* [POSTMAN](https://www.getpostman.com/)
* [Morgan](https://www.npmjs.com/package/morgan)
* [Winston](https://www.npmjs.com/package/winston)