Comenzaremos creando un servidor Web sencillo, pero antes debemos clonar nuestro repositorio base en un directorio en el sistema:

```
git clone https://github.com/gmoralesc/nodejs --branch develop
```

Luego ingresamos en el directorio:

```
cd nodejs
```

Antes de empezar a trabajar creamos una rama:

```
git checkout -b feature/01-simple-web-server
```

Tomaremos el ejemplo de la documentación de _Node JS_ y reemplazamos el contenido del archivo `index.js` por el siguiente fragmento de código:

```javascript
const http = require('http');

const hostname = '127.0.0.1';
const port = 3000;

const server = http.createServer((req, res) => {
  res.statusCode = 200;
  res.setHeader('Content-Type', 'text/plain');
  res.end('Hello World\n');
});

server.listen(port, hostname, () => {
  console.log(`Server running at http://${hostname}:${port}/`);
});
```

* [Simple Web Server](https://nodejs.org/dist/latest-v6.x/docs/api/synopsis.html#synopsis_example)

Para ejecutarlo utilizamos la siguiente línea de comando:

```
npm start
```

Abrimos el navegador y navegamos hacia la siguiente dirección.

```
http://localhost:3000/
```

Como pueden ver la respuesta ha sido enviada al usuario, pero sin ningún formato con solo utilizar el módulo de `http`

Antes de finalizar hacemos commit de nuestro trabajo

```
git add index.js
git commit -m "Create a simple Web Server"
```

Mas información:

* [HTTP](https://nodejs.org/dist/latest-v6.x/docs/api/http.html)

***

Siguiente: [Utilizando Express](Utilizando-Express)