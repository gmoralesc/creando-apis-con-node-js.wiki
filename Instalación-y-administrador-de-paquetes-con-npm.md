Una vez instalado _Node JS_ el ejecutable de _npm_ queda también instalado en el sistema, _npm_ es un administrador de paquetes para _Node JS_ en su [página oficial](https://www.npmjs.com/) se pueden buscar paquetes que proveen todo tipo de funcionalidad a _Node JS_, para comprobar la versión instalada:
```
npm --version
```

## Instalar paquetes locales

En _Node JS_ se puede instalar los paquetes de varias maneras: locales y globales, estos primeros se instalan en el directorio actual que se encuentre la terminal, lo cual es muy importante antes de ejecutar el comando de instalación.

Si no se conoce el nombre especifico del paquete se puede consultar en la [página oficial de npm](https://www.npmjs.com/), pero tambien se puede consultar desde la linea de comando:
```
npm search moment
```

> El término busca en el título y la descripción del paquete

Para instalar el paquete de manera local
```
npm install moment
```

Nótese que dentro del directorio actual se ha creado un directorio llamado ```node_modules``` y dentro de este mismo se encuentra el paquete que acabamos de instalar. Esta convención es utilizada por _Node JS_ para almacenar todos los paquetes que se instalen en el directorio del proyecto y este mismo es utilizado para resolver las dependencias entre los diferentes paquetes.

En la versión 2 de _npm_ dentro de cada uno de los paquetes instalados puede tener su directorio propio ```node_modules``` con las dependencias que ellos necesitan, pero desde la versión 3 de _npm_ todas los paquetes y sus dependencias son instaladas en el directorio ```node_modules``` del directorio raíz del proyecto, este es un cambio muy importante para tener en cuenta a la hora de incluir los paquetes en los módulos de _Node JS_.

Podemos ver el contenido del directorio de ```node_modules``` con
```
ls node_modules
```

## Utilizar paquetes 

Ubicados en el directorio donde creamos un archivo llamado ```app.js``` con el siguiente texto:
```
var moment = require("moment");
console.log( moment().format("LLLL") );
```

Y lo ejecutamos en la consola:
```
node app.js
```

Viendo como resultado la fecha actual formateada

Mas información de la librería moment:
* [Moments](https://momentjs.com/docs/)

## Instalar paquetes globales

Los paquetes globales como su nombre lo sugiere no se instalan en ningún directorio local y pueden ser utilizados en cualquier otro directorio, el uso más apropiado es para ejecutables:

Instalamos el paquete de _jshint_ de manera global adicionando la bandera ```-g``` o ```--global```, este paquete nos ayuda a comprar la sintaxis Javascript de los archivos

```
npm install -g jshint
```

> Nótese que adicionalmente _npm_ creo un acceso directo de archivo ejecutable para ser utilizado en la terminal

Modificamos nuestro programa para añadir el error intencional añadiendo esta linea al final del archivo

```
var ups = ;
```

Y ejecutamos la comprobación de sintaxis 
```
jshint app.js
```

> Muchos paquetes globales son inclusive utilizados para crear muchos scripts de flujos de trabajo local en el sistema.

## Inicializando un proyecto de _Node JS_

create project directory
npm init
package.json
nomenclatura de versiones de paquetes (semver)
npm install -D rimraf
npm uninstall

simple small program using without using modules