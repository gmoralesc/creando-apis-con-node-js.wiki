```javascript
...

exports.get = (req, res, next) => {
    const id = req.params.id;
    // Sanatize input

    User.findById(id)
        .then( user => {
            if (user) {
                res.json(user);
            } else {
                res.json({
                    "message": "User not found"
                });
            }
        })
        .catch( err => {
            next(new Error(err));
        });
};

...
```

```javascript

...

exports.put = (req, res, next) => {
    const id = req.params.id;
    const body = req.body;

    //Sanatize input 
    User.findById(id)
        .then( user => {
            if (user) {
                user = _.merge(user, body);
                return user.save();
            } else {
                res.json({
                    "message": "User not found"
                });
            }
        })
        .then( updated => {
            res.json(updated);
        })
        .catch( err => {
            next(new Error(err));
        });
};

...

```

```javascript
...

router.param("id", controller.params);

router.route("/")
    .get(controller.all)
    .post(controller.post);

...
```

```javascript
...

exports.params = (req, res, next, id) => {
    User.findById(id)
        .then( user => {
            if (user) {
                req.user = user;
                next();
            } else {
                res.json({
                    "message": "User not found"
                });
            }
        })
        .catch( err => {
            next(new Error(err));
        });
};

...
```

```javascript
...

exports.get = (req, res, next) => {
    const user = req.user;
    res.json(user);
};

...
```

```javascript
...

exports.put = (req, res, next) => {
    const body = req.body;
    //Sanatize input 
    
    const user = _.merge(req.user, body);

    user.save()
        .then( updated => {
            res.json(updated);
        })
        .catch( err => {
            next(new Error(err));
        });
};

...
```

```javascript
exports.delete = (req, res, next) => {
    const user = req.user;
    
    user.remove()
        .then(removed => {
            res.json(removed);
        })
        .catch( err => {
            next(err);
        });
};
```