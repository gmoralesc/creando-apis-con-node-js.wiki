Los módulos son una de los aspectos más poderosos de _Node JS_. Permiten organizar el código estableciendo así las mejores prácticas cómo: separar la responsabilidad, reutilizar el código y ejecutar pruebas independientes.

Los módulos de _Node JS_ utilizan una nomenclatura llamada _CommonJS_ que es diferente a la nomenclatura utilizada en el navegador con la última definición de ECMAScript 2015 (O comúnmente conocido como ES6), pero ambos cumplen la misma función. Aunque en el mundo de _Node JS_ es más común el uso de _Common JS_ también se pueden utilizar los _ES6 modules_ con ayuda de un transpilador de código como babel. En esta sección se discutirá los módulos en notación _Common JS_.

En las secciones anteriores ya habíamos "importado" módulos:

```
var moment = require("moment");
```
 

El uso de `require` es el que permite importar el módulo y "almacenarlo" en la variable establecida para utilizarlo en el programa, finalmente un módulo termina siendo un archivo que puede tener variables y funciones y este a su vez puede tener más módulos. Veamos el siguiente ejemplo:
```
var sum = require("./sum");
```
 

A diferencia del primer ejemplo el anterior tiene el prefijo "./" el cual indica que es un módulo local del programa, es decir que no lo buscará en el directorio de `node_modules` o en otras palabras un módulo dentro de la misma ruta del archivo que lo requiere. Las rutas especificadas en el `require` son relativas, por lo tanto si el módulo requerido está en un nivel superior y dentro de otro directorio llamado `utils` ser escribiría de la siguiente manera:
```
var sum = require("./../utils/sum");
```

Nótese que los archivos no tienen la extensión `.js`, la cual no es necesaria, el sistema asume que tienen esta extensión.


Mas información acerca:
* [Node JS Modules](https://nodejs.org/docs/latest/api/modules.html)
* [CommonJS](http://www.commonjs.org/)
* [ES6 Modules](https://babeljs.io/learn-es2015/#ecmascript-2015-features-modules)




