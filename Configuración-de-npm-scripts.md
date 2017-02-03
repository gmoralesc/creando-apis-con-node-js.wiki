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
_npm_ tiene varios


__DRAFT__
npm start
npm run
npm lint

