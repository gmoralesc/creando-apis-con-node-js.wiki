En sección anterior pudimos obser cómo ejecutar un archivo de Javascript con Node JS:

```
node app.js
```

En ejemplo anterior utilizamos el comando ```node``` y le enviamos el argumento de ```app.js``` para que ejecutarlo, pero realmente _Node JS_ lo evalúa con el entorno de REPL (**R**ead **E**val **P**rint **L**oop), por lo cual se puede utilizar la línea de comando para evaluar expresiones también, ingresamos al modo REPL digitando solo el comando de ```node```:

```
node
```

Se pueden escribir expresiones como: ```1+1``` o ```"A" === "A"```, como su nombre lo dice

1. Lee la expresión
2. Evalua la expresión
3. Imprime el resultado
4. Repite el proceso

Para salir de este ciclo se puede utilizar la combinación de teclas ```Ctrl+C``` dos veces seguidas o la expresión ```process.exit(0)``` (El cual veremos en la próxima sección)

