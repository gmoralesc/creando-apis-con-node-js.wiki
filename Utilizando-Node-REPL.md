En sección anterior pudimos obser cómo ejecutar un archivo de Javascript con Node JS:

```
node app.js
```

En ejemplo anterior utilizamos el comando ```node``` y le enviamos el argumento de ```app.js``` para que ejecutarlo, pero realmente _Node JS_ lo evalúa con el entorno de REPL (**R**ead **E**val **P**rint **L**oop), por lo cual se puede utilizar la línea de comando para evaluar expresiones también, ingresamos al modo REPL digitando solo el comando de ```node```:

```
node
```

Se pueden escribir expresiones como: ```1+1``` y presionar la tecla ```ENTER``` o expresiones como ```"A" === "A"```, como su nombre lo dice

1. Lee la expresión
2. Evalua la expresión
3. Imprime el resultado
4. Repite el proceso

Para salir de este ciclo se puede utilizar la combinación de teclas ```Ctrl+C``` dos veces seguidas o la expresión ```process.exit(0)``` (El cual veremos en la próxima sección)

Inclusive se podria escribir un mini programa (La palabra ```ENTER``` se coloca para indicar cuando se presiona dicha tecla):

```
node (ENTER)
var a = 0; (ENTER)
if (a === 0) { (ENTER)
 console.log("a == 0"); (ENTER)
}
```

Se puede notar que al escribir la expresión ```if (a === 0) {``` y presionar la tecla ```ENTER``` esta expresión no se evaluó inmediatamente, ya que en la presencia del ```{``` indica la presencia de un bloque y al ingresar la expresión ```}``` se termina evaluando todo el bloque como una expresión.

Otra opciones como la tecla ```TAB``` el cual muestra un listado de todas las funciones disponibles, el listado de comandos están disponibles con el comando ```.help```. Node REPL es muy útil para hacer un depurado del programa o probar funcionalidades de manera muy rápida.

Mas información acerca de Node REPL:
* [Node REPL](https://nodejs.org/api/repl.html) 