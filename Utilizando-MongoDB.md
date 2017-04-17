MongoDB es una muy buena base de datos NoSQL que ha tomado gran popularidad y se puede integrar con _Node JS_ muy facilmente a traves de "mongoose".

### Instalar MongoDB

En la [página oficial de MongoDB] están todas las instrucciones para su instalación dependiendo del sistema operativo, una vez terminado el proceso verificamos en la consola si fue instalando correctamente, para lo cual abrimos una nueva sesión de terminal (Con esta serian 3) y ejecutamos el siguiente comando:

```
mongod
```

Este comando nos permite iniciar el `daemon` de mongoDB para que se ejecute y nos permita interactuar con la base de datos para desarrollo local. Normalmente no se interactúa en esta consola, solo muestra el historial de los eventos.

Mas información
* [MongoDB](https://www.mongodb.com/)

### Interactuar con la consola de MongoDB

Abrimos una nueva sesión de la consola para interactuar con MongoDB, para esto ejecutamos el comando:

```
mongo
```

Aquí podremos crear bases de datos, colecciones (Lo que sería similar a las tablas en bases de datos SQL) y operaciones con los datos. Pero también existe una herramienta recomendada para esto, la cual es Robomongo que nos brinda una interfaz gráfica para interactuar con MongoDB.

Mas información
* [MongoDB - Getting Started](https://docs.mongodb.com/getting-started/shell/)
* [Robomongo](https://robomongo.org/)

## Conectando MongoDB

* [Mongoose](https://www.npmjs.com/package/mongoose)