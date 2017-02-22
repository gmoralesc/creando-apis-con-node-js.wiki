## Core libraries

_Node JS_ está escrito en C++ y utiliza librerías como **V8**, la cual es la encargada de convertir el código _Javascript_ en código de máquina. 

De hecho esta librería (V8) tambíen está escrita en C++ (originalmente fue creada por Google y posteriormente liberada como Open Source) por lo tanto _Node JS_ la incluye dentro de su código fuente para poder utilizar todas sus funcionalidades, otro ejemplo es Google Chrome también escrito en C++ y de igual manera utiliza V8 como librería "engine" de _JavaScript_ pero la implementación que este hace es para Web y no para "desktop"/"server" como _Node JS_. 

Otras librerías utilizadas por _Node JS_ (también hechas en C++) esta **libuv** que agrega el soporte para todas las operaciones _asincrónicas de entrada / salida_, esto quiere decir que _Node JS_ soporta el uso de librerías escritas en C++.

|      Node JS      |
|:-----------------:|
|     Javascript    |
|      C++ / V8     |
| Código de máquina |

Mas información acerca de V8:
* [Código fuente Node JS](https://github.com/nodejs/node)
* [V8](https://developers.google.com/v8/)
* [Código fuente V8](https://github.com/v8/v8)
* [Código fuente libuv](https://github.com/libuv/libuv)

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
Siguiente: [Ejercicio-2 - IMC Calculator](Ejercicio-2---IMC-Calculator)