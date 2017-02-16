## Core libraries

_Node JS_ utiliza por defecto la librería **V8** como "engine" de _Javascript_, originalmente fue creada por Google y posteriormente liberada como Open Source, actualmente es la misma que utiliza el navegador Google Chrome igualmente como "engine" de _Javascript_. Esta librería está escrita en C++ y es la encargada de convertir el código _Javscript_ en código de máquina, pero adicionalmente _Node JS_ utiliza otras librerías hechas en C++ como **libuv** para todas las operaciones _I/O asincrónicas_. Por lo cual este sería la arquitectura utilizada por _Node JS_ con V8:

|      Node JS      |
|:-----------------:|
|     Javascript    |
|      C++ / V8     |
| Código de máquina |

Mas información acerca de V8:
* [V8](https://developers.google.com/v8/)
* [libuv](https://github.com/libuv/libuv)

## Process Object

El objeto `process` es un objeto global (este concepto se ampliará en la siguiente sección) para _Node JS_, es decir que se puede utilizar en cualquier parte del programa, pues no depende de ningún contexto. Este provee información acerca del proceso actual y algunas características del sistema donde se está ejecutando la instancia de _Node JS_.

Para ver la información que contiene el objeto process:
```
node -p "process"
```

> La bandera `-p` evalúa e imprime por pantalla la expresión que se introduce como parámetro.

Como se puede observar tiene bastante información, pero se puede acceder directamente a información específico ya que es un objeto de javascript.

```
node -p "process.versions"
```

Aquí se puede obtener información importante acerca de las librerías "core" con sus respectivas versiones. 

Una de las secciones más utilizadas del objeto _process_ es `process.env` que contiene información del entorno donde se esta ejcutando el proceso actual de node, pero como habíamos mencionado _process_ es un objeto de Javascript por lo cual también se puede almacenar información, como por ejemplo el puerto por defecto en que se ejecutara la aplicación.

Lo interesante es que estas variables se pueden establecer en el sistema y no en el código fuente de la aplicación, brindado así la posibilidad de establecer información específica para cada entorno: desarrollo, pruebas, producción, etc.

```
node
var port = process.env.PORT || 3000;
console.log(port);
```

En el código anterior si el sistema no tiene la variable `process.env.PORT` se asigna el valor de `3000` como valor por defecto.

Mas información acerca del objeto _process_:
* [process](https://nodejs.org/api/process.html)

***
Siguiente: [Ejercicio-2 - IMC-Calculator](Ejercicio-2---IMC-Calculator)