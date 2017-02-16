Los módulos son una de los aspectos más poderosos de _Node JS_. Permiten organizar el código estableciendo así las mejores prácticas cómo: separar la responsabilidad, reutilizar el código y ejecutar pruebas independientes.

Los módulos de _Node JS_ utilizan una nomenclatura llamada _CommonJS_ que es diferente a la nomenclatura utilizada en el navegador con la última definición de ECMAScript 2015 (O comúnmente conocido como ES6), pero ambos cumplen la misma función. Aunque en el mundo de _Node JS_ es más común el uso de _Common JS_ también se pueden utilizar los _ES6 modules_ con ayuda de un transpilador de código como babel. En esta sección se discutirá los módulos en notación _Common JS_.

En las secciones anteriores ya habíamos "importado" módulos:

```javascript
var moment = require("moment");
```
 

El uso de `require` es el que permite importar el módulo y "almacenarlo" en la variable establecida para utilizarlo en el programa, finalmente un módulo termina siendo un archivo que puede tener variables y funciones y este a su vez puede tener más módulos. Veamos el siguiente ejemplo:
```javascript
var sum = require("./sum");
```
 

A diferencia del primer ejemplo el anterior tiene el prefijo "./" el cual indica que es un módulo local del programa, es decir que no lo buscará en el directorio de `node_modules` o en otras palabras un módulo dentro de la misma ruta del archivo que lo requiere. Las rutas especificadas en el `require` son relativas, por lo tanto si el módulo requerido está en un nivel superior y dentro de otro directorio llamado `utils` ser escribiría de la siguiente manera:
```javascript
var sum = require("./../utils/sum");
```

Nótese que los archivos no tienen la extensión `.js`, la cual no es necesaria, el sistema asume que tienen esta extensión.

Creemos un módulo simple, crear un archivo llamado `sum.js` y colocar el siguiente código:

```javascript
function sum(x, y) {
  return x+y;
}

module.exports = sum;
```

Este módulo contiene una función que recibe dos argumentos y devuelva la suma de estos, pero la palabra especial `module.exports` permite "publicar" ese función para que pueda ser utilizada fuera del módulo.

A continuación se crea otro archivo llamado `app.js` en el mismo directorio de `sum.js`, para utilizar el módulo creado:
```javascript
var sum = require("./sum");
console.log( sum(40,2) );
```

Ejecutamos la aplicación:
```
node app.js
```

El módulo creado puede ser reutilizado, puede ser probado independiente del contexto donde se requiere y solo tiene una responsabilidad.

Ahora un módulo no solamente puede tener una sola función, renombrar el archivo de `sum.js` por `math.js` y agregar el siguiente código:

```javascript
var pi = 3.141593;

function sum(x, y) {
  return x + y;
}

function subtracion(x, y) {
  return x-y;
}

function circleArea(r){
  return pi*r*r;
}

module.exports = {
  sum: sum,
  sub: subtracion,
  pi: pi
};
```

Podemos observar diferentes cambios en este nuevo módulo:
* Se pueden exportar funciones y variables
* Es posible establecer un alias con que se exporta la función o variable
* No es necesario exportar todas las funciones o variables del módulo
* Las funciones o variables que no se exporten no estarán disponibles cuando se importe el módulo

> Una sintaxis equivale de `module.exports` para el módulo de `math.js`, sin necesidad de utilizar el `module.exports`:
```javascript
module.exports.sum = function (x, y) {
  return x + y;
}
```
Finalmente `exports` es un objeto.

A continuación modificamos `app.js` para importar el nuevo módulo:

```javascript
var mathFuncs = require("./math");

console.log( mathFuncs.sum(40,2) );
console.log( mathFuncs.sub(100,58) );
console.log( mathFuncs.pi );
```

Nuevamente podemos observar varios cambios:
* La variable que requiere el módulo no necesariamente se debe llamar igual que el módulo
* La variable `mathFuncs` es un objeto con varias propiedades y funciones que se puede acceder mediante el "."

Ejecutamos la aplicación:
```
node app.js
```

Se recomienda establecer una buena organización de directorios para organizar los módulos de la aplicación y se puede aprovechar la convención del archivo `index.js`, es decir si dentro del directorio de la aplicación tengo un directorio llamado `utils` y dentro un módulo llamado `index.js` se podría importar de la siguiente manera:

```javascript
var utils = require("./utils");
```

Si no existe el archivo `utils.js` en el directorio actual del archivo que requiere el módulo, el sistema buscará un directorio llamado `utils` y dentro un módulo llamado `index.js`

Mas información acerca:
* [Node JS Modules](https://nodejs.org/docs/latest/api/modules.html)
* [CommonJS](http://www.commonjs.org/)
* [ES6 Modules](https://babeljs.io/learn-es2015/#ecmascript-2015-features-modules)

***
Siguiente: [Global objects](Global-objects)