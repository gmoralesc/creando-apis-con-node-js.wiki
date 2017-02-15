Muchas veces repetimos una y otra vez el mismo comando en la terminal, estas tareas repetitivas se pueden automatizar para agilizar el trabajo y npm lo hace a través de los _scripts_, si observamos nuevamente el contenido del archivo ```package.json``` podemos observar la siguiente sección:

```json
"scripts": {
  "test": "echo \"Error: no test specified\" && exit 1"
},
```

En esta sección se pueden especificar los comandos que se desean utilizar en la consola, en el texto anterior está configurada el _script_ ```test``` que solo imprime una cadena por pantalla indicando que aún no se han configurado las pruebas, este _script_ se puede ejecutar de la siguiente manera:
```
npm test
```

## "Build in scripts"

_npm_ tiene varios alias de _scripts_ listos para trabajar como ```test``` que vimos en la sección anterior, que como su nombre lo dice es para ejecutar las pruebas del proyecto, otro casi mandatorio es el _script_ ```start``` que se ha convertido es una convención para iniciar los proyectos en _Node JS_, el cual configuraremos a continuación.

Antes de agregar el _script_ tengamos en cuenta que en la llave ```main``` del archivo ```package.json``` está sugerido el archivo de entrada para ejecutar nuestro programa llamado ```index.js```, creemos el archivo en blanco primero.
```
touch index.js
```

Modificamos la sección de ```scripts``` del archivo ```package.json```
```json
"scripts": {
  "start": "node index.js",
  "test": "echo \"Error: no test specified\" && exit 1"
},
```

Una vez ejecutemos el siguiente comando:
```
npm start
```

Ejecutará los comandos configurados en el _script_ que no es mas que ejecutar _Node JS_ con el parámetro del archivo de entrada del programa, como lo realizamos en la sección anterior. 

## _Scripts_ personalizados

Es posible crear _scripts_ personalizados para ejecutar diferentes tipos de tareas, en la sección anterior instalamos el paquete global _jshint_, que comprueba la sintaxis de los archivos de javascript, agreguemos un _scripts_ personalizado que compruebe los archivos del proyecto
```json
"scripts": {
  "start": "node index.js",
  "lint": "jshint **.js",
  "test": "echo \"Error: no test specified\" && exit 1"
},
```

Para ejecutar esta tarea personalizada esta vez añadimos el prefijo ```run```, pues no es una "build in script", es un _script_ personalizado. 
```
npm run lint
```

Algo muy importante es que el paquete de JSHint esta instalado de manera global y depende de este para poder ejecutar la tarea, se recomienda instalarlo de manera local en el proyecto para desarrollo:
```
npm i -D jshint
```

Para listar todas las tareas que se pueden ejecutar con _npm_
```
npm run
```

## Convenciones en proyecto que incluyen npm

Normalmente todos los proyectos que utilicen _npm_ como administrador de paquetes y dependencias (incluye no solo proyectos en Node JS también incluye proyectos de Front End con javascript) utiliza la siguiente convención cada vez que se descarga o clona un proyecto:

1. ```npm install```
2. ```npm start```

Y si desea ejecutar las pruebas ```npm test```

## Pre y post _scripts_

Es posible tomar partida de la convención de los _scripts_ de _npm_ para ejecutar otros scripts antes y después de cada _script_ por ejemplo:
```json
"scripts": {
  "postinstall": "npm test",
  "prestart": "npm run lint",
  "start": "node index.js",
  "lint": "jshint **.js",
  "test": "echo \"Error: no test specified\" && exit 1"
},
```

En el ejemplo anterior se especifica que luego de ejecutar ```npm install``` se ejecutarán automáticamente los comandos (no está limitado solo a ejecutar otros _scripts_) especificados en el _script_ ```postinstall``` y antes de ejecutar el _script_ ```npm start``` se ejecutarán automáticamente los comandos especificados en el _script_ ```prestart```.

***
Siguiente: [Ejercicio 1 - Greeting](Ejercicio-1---Greeting)