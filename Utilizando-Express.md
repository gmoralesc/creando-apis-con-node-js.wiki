Express es un módulo con un nivel de popularidad muy alto e inclusive [Node JS lo adoptó Express](https://nodejs.org/en/blog/announcements/foundation-express-news/){:target="_blank"} dentro de su ecosistema, según la definición en su [página Web](http://expressjs.com/){:target="_blank"}: "Con miles de métodos de programa de utilidad HTTP y middleware a su disposición, la creación de una API sólida es rápida y sencilla.", por lo tanto es un candidato muy bueno para crear una API.

### Añadiendo Express

Antes de continuar vamos a crear una rama para trabajar:

```
git checkout -b feature/02-using-express
```

Instalamos el módulo de ``express`` como una dependencia de nuestro proyecto

```
npm install express --save
```

Luego reemplazamos el código existente del archivo `index.js`por el siguiente:

```javascript
"use strict";

const express = require('express');
const app = express();

const hostname = '127.0.0.1';
const port = 3000;

app.get('/', (req, res) => {
  res.send('Hello World\n');
});

app.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```
[02-using-express - Add express - Git diff](https://github.com/gmoralesc/nodejs/commit/5f313bb35e277ad0a68043f583657f9e312ef59c){:target="_blank"}

Si el servidor se está ejecutando lo detenemos con `CTRL+C`, lo ejecutamos nuevamente `npm start` y navegamos en la dirección `http://localhost:3000`.

Aparentemente vemos el mismo resultado, pero `express` nos ha brindado un poco mas de simplicidad en el código y ha incorporado una gran cantidad de funcionalidades, las cuales veremos más adelante.

Antes de finalizar hacemos commit de nuestro trabajo

```
git add .
git commit -m "Add express"
```

### Añadir Nodemon en desarrollo

Añadimos nodemon como una dependencia solo para desarrollo, la cual nos brindará la opción de que después de guardar cualquier archivo en el directorio de trabajo, nuestra aplicación se vuelva a reiniciar automáticamente evitando que tengamos que detenerla e iniciarla manualmente cada vez que realizemos un cambio.

```
npm install nodemon -D 
```

Luego modificamos la sección de `scripts` del archivo `package.json` de la siguiente manera:

```javascript
"scripts": {
    "start": "node index",
    "dev": "nodemon index",
    "test": "echo \"Error: no test specified\" && exit 1"
  },
```
[02-using-express - Add nodemon and dev script - Git diff](https://github.com/gmoralesc/nodejs/commit/7e9a45faef0bb80ecf71bb299306bcfc048c1f83){:target="_blank"}

Si el servidor se está ejecutando lo detenemos con `CTRL+C`, pero esta vez lo ejecutamos con `npm run dev` y navegamos en la dirección `http://localhost:3000`.

Antes de finalizar hacemos commit de nuestro trabajo

```
git add .
git commit -m "Add nodemon and dev script"
```

## Organizando la aplicación

Antes de continuar vamos a organizar nuestra aplicación, crearemos diferentes módulos cada uno con su propósito específico. Creamos un directorio llamado `server` donde se almacenarán todos los archivos relacionados como su mismo nombre lo dice: servidor, además del API y los archivos de configuración. 

```
mkdir server
touch server/index.js
mkdir -p server/config
touch server/config/index.js
```

Copiamos el contenido de nuestro archivo `index.js` y lo pegamos en `server/index.js` con las siguientes modificaciones:

```javascript
"use strict";

const express = require('express');
const app = express();

app.get('/', (req, res) => {
  res.send('Hello World\n');
});

module.exports = app;
```

Como podemos observar ahora nuestra aplicación de `express` es un módulo que tiene una sola responsabilidad de levantar nuestra aplicación, además los módulos son mas fáciles de hacer "unit Testing".

En el archivo `server/config/index.js` centralizamos todas las configuraciones de la aplicación que hasta el momento tenemos y nuevamente lo exportamos como un módulo:

```javascript
"use strict";

const config = {
    hostname: "127.0.0.1",
    port: 3000
};

module.exports = config;
```

De vuelta en nuestro archivo raíz `index.js`, lo reescribimos quitándole las múltiples responsabilidades que tenia y dejándolo solo con la responsabilidad de hacer el "boostraping" de la aplicación utilizando los módulos creados posteriormente:

```javascript
"use strict";

const app = require("./server");

const config = require("./server/config");

app.listen(config.port, config.hostname, () => {
  console.log(`Server running at http://${config.hostname}:${config.port}/`);
});
```

[02-using-express - Organizing the app - Git Diff](https://github.com/gmoralesc/nodejs/commit/9029d7e1013e05673217bf3303ce21f3d8c9b520){:target="_blank"}

Si visitamos nuevamente el navegador en la dirección `http://localhost:3000` todo debe estar funcionando sin ningún problema.

Antes de finalizar hacemos commit de nuestro trabajo

```
git add .
git commit -m "Organizing the app"
```

Mas información:
* [Express JS](http://expressjs.com/){:target="_blank"}
* [Nodemon](https://www.npmjs.com/package/nodemon){:target="_blank"}