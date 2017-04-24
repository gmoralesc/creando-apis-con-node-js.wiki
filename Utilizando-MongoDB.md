MongoDB es una muy buena base de datos NoSQL que ha tomado gran popularidad y se puede integrar con _Node JS_ muy facilmente a traves de "mongoose".

### Instalar MongoDB

En la [página oficial de MongoDB](https://www.mongodb.com/) están todas las instrucciones para su instalación dependiendo del sistema operativo, una vez terminado el proceso verificamos en la consola si fue instalando correctamente, para lo cual abrimos una nueva sesión de terminal (Con esta serian 3) y ejecutamos el siguiente comando:

```
mongod
```

Este comando nos permite iniciar el `daemon` de mongoDB para que se ejecute y nos permita interactuar con la base de datos para desarrollo local. Normalmente no se interactúa en esta consola, solo muestra el historial de los eventos.

Mas información
* [MongoDB](https://www.mongodb.com/)

### Interactuar con la consola de MongoDB

Abrimos una nueva sesión de la consola para interactuar con MongoDB, para esto ejecutamos el comando:

```
mongo
```

Aquí podremos crear bases de datos, colecciones (Lo que sería similar a las tablas en bases de datos SQL) y operaciones con los datos. Pero también existe una herramienta recomendada para esto, la cual es Robomongo que nos brinda una interfaz gráfica para interactuar con MongoDB.

Mas información
* [MongoDB - Getting Started](https://docs.mongodb.com/getting-started/shell/)
* [Robomongo](https://robomongo.org/)

## Conectando MongoDB

Antes de continuar vamos a crear una rama para trabajar:

```
git checkout -b feature/07-using-mongoose
```

Una vez mongodb esté ejecutándose en nuestras máquinas, podemos conectar _Node JS_ con la base de datos de mongoDB, para esto vamos a utilizar un paquete de npm muy famoso llamado "mongoose", procedemos a instalar nuestro paquete:

```
npm install mongoose --save
```
 

Vamos a necesitar un URL que nos indique a que base de datos debemos conectarnos, para esto vamos a añadirla en nuestra archivo de configuración (`server/config/index.js`):

```javascript
"use strict";

const config = {
    hostname: "127.0.0.1",
    port: 3000,
    db: {
        url: "mongodb://localhost/nodejsblog"
    }
};

module.exports = config;
```

Como podemos observar el protocolo de conexión será `mongodb` en nuestra máquina local `localhost` y el nombre de la base de datos será `nodejsblog`.

Ahora en nuestro archivo del servidor (`server/index.js`) añadimos nuestro paquete, la configuración y nos conectamos:

```javascript
...

const bodyParser = require('body-parser');
const mongoose = require("mongoose");

const config = require("./config")
const api = require("./api/v1");

// Connect to database
mongoose.connect(config.db.url);

const app = express();

...
```

[feature/07-using-mongoose - Add mongoose and connect to database - Git Diff](https://github.com/gmoralesc/nodejs/commit/ab123c35ac2515baa2801b1f833cf90f25f2778b)

Si `nodemon` se está ejecutando, guardamos el archivo y no vemos ningún error, entonces quiere decir que todo el proceso fue satisfactorio, de lo contrario debemos revisar que el "daemon" de mongodb se esté ejecutando y/o esté correctamente instalado.

Antes de continuar guardamos nuestro progreso:

```
git add .
git commit -m "Add mongoose and connect to database"
```

Mas información:
* [Mongoose](https://www.npmjs.com/package/mongoose)

***
Siguiente: [Mongoose Schemas](Mongoose-Schemas)