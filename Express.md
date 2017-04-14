# Crear un Web Server con Node JS

Comenzaremos creando un servidor Web sencillo, pero antes debemos clonar nuestro repositorio base en un directorio en el sistema:

```
git clone https://github.com/gmoralesc/nodejs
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

--

3. Replace Simple Web Server with Express - _Route_
4. Start Script and nodemon 
5. Config file

--

6. 404 Message - _Middleware_
7. 500 Message - _Error_
8. Log Router (Morgan) and Logger (Winston)
9. Reorganize modules server and index

--

10. Setup Basic API in Server File with Route - _Route_
11. Create a separate module for API - _app.use_ and _Router_
12. Create a separate module for USERS
12. Create a separate module for USERS Routes

--

13. App versions -- copy v2 example
14. Create a controller for USERS Routes
15. REST Layout and Boilerplate controller routes
16. Getting params and bodyparser - get/1 req.params.id , post/1 BODY PARSER req.body.id, url-www-encoded, json
17. faker

--

17. Install mongodb, robomongo. mongoose
18. config db > url
19. users-model.js > post controller
20. get all, promise signature and blue bird
21. get one, update, route params id, exports params
22. delete

--

23. Categories CRUD
24. Post relationship
