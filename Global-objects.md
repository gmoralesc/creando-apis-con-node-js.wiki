En una aplicación de _Node JS_ existen varios objetos y funciones _globales_, es decir que están disponible en toda la aplicación de _Node JS_ sin necesidad de incluir ningún módulo, un ejemplo de estos vistos anteriormente son: `process`, `console`, `exports`, `module` y `require`.

Existe un objeto global llamado de igual form `global` este objeto en particular es el objeto que se encuentra en el nivel superior del "scope" en la aplicación de _Node JS_, una analogía con el entorno de Navegador sería el objeto `window`. Ya que está disponible en toda la aplicación y en el nivel superior del "scope" muchas veces es utilizado para guardar variables y consultarlas en otros módulos, lamentablemente esto no es una buena práctica ya que se debe obviar el uso de variables globales, ya que no se puede tener un control total sobre estas, pues pueden ser sobreescritas por cualquier módulo en cualquier parte.

Mas información acerca de los objetos globales:
* [Global Objects](https://nodejs.org/api/globals.html)

***
Siguiente: [Ejercicio 3 - IMC Calculator modular](Ejercicio-3---IMC-Calculator-modular)
