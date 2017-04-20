## Objetivo

1. De la misma manera que creamos el layout API para la entidad `users` duplicar este layout para nuestras otras dos entidades: `posts` and `categories`, copiando y editando los respectivos enlaces en los archivos de ruta. Resultando la siguiente estructura de directorio API:

```
api/
  v1/
    controllers/
      categories.js
      posts.js
      users.js
    routes/
      categories.js
      posts.js
      users.js
```

2. Editar el archivo de montaje de nuestro API (`server/api/v1/index.js`) para que todas las rutas queden relacionadas.

3. Guardar el progreso con el siguiente mensaje de commit: "Create API layout for Categories and Posts"

4. Crear un "Pull requests" a la rama "master".

## Recomendaciones

* Copiar un archivo a la vez en cada dominio (routes, controllers)
* Verificar que cada archivo quede enlazado correctamente
* Probar todas las rutas

***
Siguiente: [Utilizando MongoDB](Utilizando-MongoDB)