Hasta el momento todos los datos que hemos almacenados no están relacionados, es decir, no sabemos quien es el `author` de un `post` o relacionar que `categories` pertenecen a ese `post`. Para ello vamos a editar el Schema de los `Post` (`server/api/v1/schemas/posts.js`):

```javascript

...

const PostSchema = new Schema({
    title: {
        type: String,
        required: true
    },
    description: {
        type: String
    },
    author: {
        type: Schema.Types.ObjectId,
        ref: "user"
    },
    categories: [{
        type: Schema.Types.ObjectId,
        ref: "category"
    }]
}, {
    timestamps: true
});

...

```

Hemos añadido 2 nuevas propiedades al Schema de `post`, una es el `author` que tiene una referencia al Schema de `user` para identificar quien es el autor del `post` y la otra es `categories` esta última en plural ya que queremos almacenar varias categorías e inclusive es un vector ambas son de tipo `ObjectId` que es el tipo especial que utiliza mongo para las llaves únicas.

Ahora para crear un `post` necesitaremos un payload como:

```
{
  "title": "Node JS News",
  "description": "Updated everyday",
  "author": "58f6c3f5fae92a193420b0c9",
  "categories": ["58f8208f17466c3a30af9823", "5900c74f9d658bf8cc2b972d"]
}
```
> Suponiendo que los ObjectId esten creados anteriormente

Aqui surgen varias preguntas:

1. ¿Que pasa si enviamos un ObjectId invalido? Pues obtendremos un error pues el tipo no es válido.
2. ¿Que pasa si enviamos un ObjectId que no existe? Permitirá crear el documento en la colección pero a la hora de traer la información, por ejemplo del autor tendrá el valor de `null`.

Para traer la información modificamos las acciones de `all` y el middleware (en el archivo `server/api/v1/controllers/posts.js`) que nos encuentra un `post` de la siguiente manera:

```javascript

...

exports.params = (req, res, next, id) => {
    Post.findById(id)
        .populate("author categories")
        .exec()
        .then( post => {
            if (post) {
                req.post = post;
                next();
            } else {
                res.json({
                    "message": "Post not found"
                });
            }
        })
        .catch( err => {
            next(new Error(err));
        });
};

exports.all = (req, res, next) => {
    Post.find()
        .populate("author categories")
        .exec()
        .then( posts => {
            res.json(posts);
        })
        .catch( err => {
            next(new Error(err));
        });
};

...

```

La función `populate` nos permite especificar qué campos queremos "rellenar" con información y adicionalmente necesita la función `exec` para ejecutarlo.

Un ejemplo de la salida de obtener un post podria ser algo como:

```
{
  "_id": "5900c868c7a0667aadb3b927",
  "updatedAt": "2017-04-26T16:18:48.162Z",
  "createdAt": "2017-04-26T16:18:48.162Z",
  "title": "Node JS News",
  "description": "Updated everyday",
  "author": {
    "_id": "58f6c3f5fae92a193420b0c9",
    "updatedAt": "2017-04-19T01:57:09.490Z",
    "createdAt": "2017-04-19T01:57:09.490Z",
    "firstname": "Pedro",
    "lastname": "Perez",
    "__v": 0
  },
  "__v": 0,
  "categories": [
    {
      "_id": "58f8208f17466c3a30af9823",
      "updatedAt": "2017-04-20T02:44:31.444Z",
      "createdAt": "2017-04-20T02:44:31.444Z",
      "name": "Category 1",
      "__v": 0
    },
    {
      "_id": "5900c74f9d658bf8cc2b972d",
      "name": "Category 2",
      "updatedAt": "2017-04-20T02:44:31.444Z",
      "createdAt": "2017-04-20T02:44:31.444Z",
    }
  ]
}
```

[feature/07-using-mongoose - Add author and categories properties for Posts - Git Diff](https://github.com/gmoralesc/nodejs/commit/c66766bcc316e19bc53aaa09098147b39e13596c)

Antes de continuar guardamos nuestro progreso

```
git add .
git commit - "Add author and categories properties for Posts"
```

Mas información:

* [Mongoose Populate](http://mongoosejs.com/docs/populate.html)