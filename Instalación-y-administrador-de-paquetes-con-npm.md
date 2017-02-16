Una vez instalado _Node JS_ el ejecutable de _npm_ queda también instalado en el sistema, _npm_ es un administrador de paquetes para _Node JS_ en su [página oficial](https://www.npmjs.com/) se pueden buscar paquetes que proveen todo tipo de funcionalidad a _Node JS_, para comprobar la versión instalada:
```
npm --version
```

## Instalar paquetes locales

En _Node JS_ se puede instalar los paquetes de varias maneras: locales y globales, estos primeros se instalan en el directorio actual que se encuentre la terminal, lo cual es muy importante antes de ejecutar el comando de instalación.

Si no se conoce el nombre especifico del paquete se puede consultar en la [página oficial de npm](https://www.npmjs.com/)

Para instalar el paquete de manera local
```
npm install moment
```

Nótese que dentro del directorio actual se ha creado un directorio llamado ```node_modules``` y dentro de este mismo se encuentra el paquete que acabamos de instalar. Esta convención es utilizada por _Node JS_ para almacenar todos los paquetes que se instalen en el directorio del proyecto y este mismo es utilizado para resolver las dependencias entre los diferentes paquetes.

En la versión 2 de _npm_ dentro de cada uno de los paquetes instalados puede tener su directorio propio ```node_modules``` con las dependencias que ellos necesitan, pero desde la versión 3 de _npm_ todas los paquetes y sus dependencias son instaladas en el directorio ```node_modules``` del directorio raíz del proyecto, este es un cambio muy importante para tener en cuenta a la hora de incluir los paquetes en los módulos de _Node JS_.

Podemos instalar un paquete de ejemplo:
```
npm install chalk
```

Podemos ver el contenido del directorio de ```node_modules``` con
```
ls node_modules
```

Para desinstalar el paquete recién instalado:
```
npm uninstall chalk
```

## Utilizar paquetes 

Ubicados en el directorio donde creamos un archivo llamado ```app.js``` con el siguiente texto:
```javascript
var moment = require("moment");
console.log( moment().format("LLLL") );
```

Y lo ejecutamos en la consola:
```
node app.js
```

> La extensión es opcional, la siguiente línea de comando es equivalente `node app`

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

Modificamos nuestro programa `app.js` para añadir el error intencional añadiendo esta linea al final del archivo

```
var ups = ;
```

Y ejecutamos la comprobación de sintaxis 
```
jshint app.js
```

> Muchos paquetes globales son inclusive utilizados para crear muchos scripts de flujos de trabajo local en el sistema.

Mas información de la librería JSHint:
* [JSHint](https://www.npmjs.com/package/jshint)

## Inicialización e información del proyecto

Normalmente por cada proyecto de _Node JS_ se crea un directorio donde se crear e instalan todos los archivos y paquetes relacionados con este
```
mkdir greeting && cd greeting
```

Una manera efectiva de establecer la información del proyecto y administrar los archivos con sus respectivas versiones del proyecto es a través de _npm_ con el siguiente comando:

```
npm init
```

El asistente permite configurar cada uno de los valores del proyecto, por el momento pasaremos al siguiente campo con la tecla enter y al final respondemos ```yes``` y la tecla enter para terminar el procedimiento inicial.

El resultado es un archivo de texto llamado ```package.json``` el cual contiene toda la información introducida en el paso anterior, estos valores se pueden cambiar solamente guardando los cambios en el archivo.

Es posible establecer valores por defecto para el ```npm init``` como:
```
npm set init.author.name "Gustavo Morales"
npm set init.author.email "gustavo.morales@gmail.com"
npm set init.author.url "https://github.com/gmoralesc"
```

Adicionalmente toda la información se puede guardar en un archivo llamado `.npmrc` en la raíz del directorio del usuario o en la del directorio del proyecto para ser mas especifico.

Mas información acerca del archivo npmrc:
* [npmrc](https://docs.npmjs.com/files/npmrc)

Tambien es muy recomendable crear un archivo llamado `README.md` con la descripción del proyecto, pues repositorios en linea como github lo utilizan para mostrar la información del repositorio.

Mas información acerca de la nomenclatura Markdown:
* [Github Markdown](https://guides.github.com/features/mastering-markdown/)

## Administración de paquetes con el archivo `package.json`

El archivo `package.json` archivo es muy importante, pues será el manifesto de nuestra aplicación. Para instalar un paquete como dependencia en nuestro proyecto añadimos la bandera ```-S``` o ```--save```
```
npm install -S moment 
```

Si observamos el archivo ```package.json``` se ha añadido la siguiente sección:

```json
"dependencies": {
  "moment": "^2.17.1"
}
```

Indicado el listado de dependencias de nuestro proyecto y la versión instalada de cada paquete. Si otra persona copiara este proyecto e instalará las dependencias con ```npm install``` tendría la versión minima de moment equivalente a 2.17.1, el carácter (^) al inicio significa que puede instalar cualquier _upgrade_ o _patch_ de la versión 2, pero no instalará el _mayor  release_ 3 en otras palabras 2.17.1 <= x < 3.0.0. Esta nomenclatura es llamada node-semver y permite establecer que versiones pueden instalarse para el proyecto.

Mas información de la librería semver:
* [semver](https://github.com/npm/node-semver)

Existen paquetes que no son dependencias pero son necesarias en el entorno local de desarrollo, para incluirlas en nuestro manifesto se incluye la bandera ```-D```
```
npm i -D colors
```

> Muchos comandos de _npm_ tienen accesos directos, en el comando anterior se utilizó la abreviación del comando _install_ por la letra _i_

Si observamos nuevamente el archivo ```package.json```, está incluida una nueva sección para las paquetes que se van a utilizar en el entorno de desarrollo, esta es la manera como _npm_ distingue las dependencias necesarias a instalar en ambientes de producción 

```json
"devDependencies": {
  "colors": "^1.1.2"
}
```

Mas información de la librería colors:
* [colors](https://github.com/Marak/colors.js)

## Paquetes de npm y git

Es muy importante tener en cuenta que si se está utilizando un sistema de control de versión como _Git_ se debe ignorar el directorio de ```node_modules``` pues este no contiene código fuente de las librerías y estas pueden variar dependendiendo la versión que se instale, por lo tanto en la raíz del directorio se crea un archivo llamado ```.gitignore``` y se coloca la siguiente línea:

```
node_modules/
```


Con lo anterior se establece que "los" directorios que cumplan con este patrón no serán incluidos en el repositorio de Git.

> Aquí también se pueden incluir archivos como .DS_Store o Thumbs.db en el caso del sistema Windows

***
Siguiente: [Configuración de npm scripts](Configuración-de-npm-scripts)