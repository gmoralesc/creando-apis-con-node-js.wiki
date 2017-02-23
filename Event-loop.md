El "Event loop" es lo que permite a _Node JS_ realizar operaciones asincronicas (Non-blocking), a pesar de que este es "single thread", delegando operaciones al kernel del sistema siempre que sea posible. 

Para ser más descriptivos es una cola de eventos suscritos que _Node JS_ está revisando constantemente para saber cual de ellos ha terminado e invocar el código asociado a este, revisemos nuevamente el código de ejemplo de la sección anterior con una pequeña modificación:

```javascript
var fs = require("fs");

function readedFile(err, data) {
  if (err) throw err;
  console.log(data);
}

fs.readFile("/file.md", readedFile);

console.log("more work");
```

> Para mejorar la legibilidad del ejemplo hemos creado la función `readedFile` (El nombre no es tan importante).

De una manera muy simplificada, una vez ejecutamos el programa y llega a la instrucción `fs.readFile("/file.md", readedFile);`:

1. La instrucción se ejecuta y registra un "evento" en el "Event loop" con su respectivo "callback" (`readedFile`), y devuelve el control a la aplicación.
2. El "Event loop" verifica en su cola que eventos han terminado.
3. Una vez que finalice la lectura del archivo (No es posible determinar cuándo terminará pues es un operación asincrónica) se marca como finalizado el evento.
4. El "Event loop" verifica en su cola que eventos han terminado, esta vez el evento ha finalizado y por lo tanto el "Event loop" invoca el "callback" asociada a este evento, en este caso la función `readedFile`.
5. El "Event loop" saca de la cola este evento pues ya se finalizó.

En la documentación de _Node JS_ está descrito en cada una de las funciones sus respectivos eventos y "callbacks", además _Node JS_ también permite crear eventos personalizados.

El "Event loop" no solamente se pueden registrar eventos también otro tipo de operaciones, tomemos el siguiente código como ejemplo:

```javascript
setInterval(function(){
  console.log("World");
}, 1000);
console.log("Hello");
```


Primero que todo el resultado de la aplicación sería:
```
Hello
World
```

Ya que la función `setInterval` registra en el "Event loop" un "callback" después de _n_ milisegundos, en este caso el "callback" es una función anónima (Pues no tiene nombre) muy comúnmente utilizado en JavaScript.

Para concluir la programación en _Node JS_ está más orientada a Eventos que pensar en programar de manera lineal. 

Mas información del "Event loop":
* [Event loop](https://nodejs.org/en/docs/guides/event-loop-timers-and-nexttick/)
* [Timers](https://nodejs.org/api/timers.html)

***
Siguiente: [Ejercicio 4 - Interactive IMC Calculator](Ejercicio-4---Interactive-IMC-Calculator)