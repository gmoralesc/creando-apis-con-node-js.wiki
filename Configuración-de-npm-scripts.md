Muchas veces repetimos una y otra vez el mismo comando en la terminal, estas tareas repetitivas se pueden automatizar para agilizar el trabajo y npm lo hace a través de los _scripts_, si observamos nuevamente el contenido del archivo ```package.json``` podemos observar la siguiente sección:

```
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
```
"scripts": {
  "start": "node index.js"
  "test": "echo \"Error: no test specified\" && exit 1"
},
```

Una vez ejecutemos el siguiente comando:
```
npm start
```

Ejecutará los comandos configurados en el _script_ que no es mas que ejecutar _Node JS_ con el parámetro del archivo de entrada del programa, como lo realizamos en la sección anterior. 

## _Scripts_ personalizados

Es posible crear _scripts_ personalizados

__DRAFT__

npm lint
npm run

