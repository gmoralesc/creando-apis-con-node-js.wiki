Como ya habíamos mencionado anteriormente el "engine" por defecto de _Node JS_ es _V8_, la naturaleza de este es "single thread", es decir que se ejecuta línea por línea, por lo cual podríamos decir que _Node JS_ también lo es, esta afirmación no es del todo cierta pero digamos que en nivel más alto _Node JS_ es "single thread".

Pero qué sucede si estamos esperando una respuesta de la lectura de un archivo grande o una operación de Red, la aplicación tendría que esperar hasta que la operación terminará para poder continuar, pues _V8_ no tiene ninguna opción para implementar operaciones asincrónicas, lo cual dejaría muy mal parado a _Node JS_ como implementación del lado del servidor, pero _Node JS_ tiene una solución para esto llamado el "Event Loop" (el cual mostraremos mas en detalle en la próxima sección) al igual que su contraparte en el lado del cliente por ejemplo Google Chrome también utiliza _v8_ como "engine" y sabemos que la interacción del navegador es a base de eventos, pues los navegadores también implementan su propio "Event Loop".

Por lo cual es importante hacer una distinción entre el "Blocking code" y "Non-Blocking code", sencillamente este primero se ejecuta línea por línea y tiene que esperar a que termine en cambio el segundo no, para ilustrar la explicación veamos los siguientes fragmentos de código:

```javascript
var fs = require("fs");
var data = fs.readFileSync("/file.md");
console.log(data);
```

Lo importante del fragmento de código anterior es que la instrucción `console.log(data)` NO se ejecuta hasta que la operación de leer el archivo termina, esto es un clásico ejemplo de "Blocking code".

Por otra parte veamos el siguiente fragmento de código
```javascript
var fs = require("fs");
fs.readFile("/file.md", function (err, data) {
  if (err) throw err;
  console.log(data);
});
console.log("more work");
```

Sin analizar a profundidad el código, lo importante es que esta vez la aplicación puede continuar y ejecutar la instrucción `console.log("more work");` independientemente si el archivo ha terminado de leer o no, y una vez este haya terminado de leer ejecutará la instrucción `console.log(data)` a este tipo de código se llama "Non-Blocking code";

La mayoría de la programación con _Node JS_ es con "Non-Blocking code", son muy particulares los casos que es necesario utilizar "Blocking code", adicionalmente no se recomienda combinar estos dos tipos de código.  

Mas información acerca de "Blocking" vs "Non-Blocking"
* ["Blocking" vs "Non-Blocking"](https://nodejs.org/en/docs/guides/blocking-vs-non-blocking/)

***
Siguiente: [Event loop](Event loop)