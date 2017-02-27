En sección anterior pudimos observar cómo ejecutar un archivo de Javascript con Node JS:

```
node app.js
```

En ejemplo anterior utilizamos el comando `node` y le enviamos el argumento de `app.js` para que ejecutarlo, pero _Node JS_ realmente utiliza REPL (**R**ead **E**val **P**rint **L**oop), por lo cual se puede utilizar la línea de comando para evaluar expresiones, ingresamos al modo REPL digitando solo el comando:

```
node
```

Se pueden escribir expresiones como: `1+1` y presionar la tecla `(ENTER)` o expresiones como `"A" === "A"` y presionar la tecla `(ENTER)`, como su nombre lo dice:

1. Lee la expresión
2. Evaluá la expresión
3. Imprime el resultado
4. Repite el proceso

Para salir de este ciclo se puede utilizar la combinación de teclas `Ctrl+C` una vez equivale al comando `.break` (que veremos más adelante) y dos veces para salir del ciclo, también la combinación de teclas (CTRL+D) o la expresión `process.exit(0)` (El cual veremos en la próxima sección)

Inclusive se puede escribir un programa complete (La palabra `(ENTER)` se coloca para indicar cuando se presiona dicha tecla):

```
node (ENTER)
var a = 0; (ENTER)
if (a === 0) { (ENTER)
 console.log("a == 0"); (ENTER)
} (ENTER)
```

Se puede notar que al escribir la expresión `if (a === 0) {` y presionar la tecla `(ENTER)` no se evalúa inmediatamente, ya que en la presencia del `{` indica el comienzo de un bloque y al ingresar `}` se termina evaluando todo el bloque.

Todos los comandos listados a continuación son dentro de la línea de comandos de Node REPL y NO en la línea de comandos del sistema.

* La tecla `(TAB)` el cual muestra un listado de todas las funciones disponibles
* El comando `.break` o `CTRL+C` permite añadir una nueva linea.
* Para mayor comodidad se puede introducir el comando `.editor` para habilitar un editor en la línea de comando para crear con mayor facilidad el programa.
* Una vez finalizamos la sesión todas las variables se pierden, pero se puede guardar en un archivo con el siguiente comando `.save [nombre-de-archivo]`.
* De la misma manera se pueden cargar nuevamente con el comando `.load [nombre-del-archivo]`.
* El listado de otros comandos están disponibles con el comando `.help`. 

En conclusión Node REPL es muy útil para probar funcionalidades de manera muy rápida o inclusive depurar un programa.

Mas información acerca de Node REPL:
* [Node REPL](https://nodejs.org/api/repl.html) 

***
Siguiente: [process](Librerias-Core-y-el-Objecto-Process)