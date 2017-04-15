```javascript
"use strict";

const router = require("express").Router();
const logger = require("winston");

router.get("/", (req, res, next) => {
    logger.info("Get all users");
    res.json({
      "message": "Get all Users"
    });
  });

module.exports = router;
```

```javascript
"use strict";

const router = require("express").Router();

const usersRoutes = require("./routes/users");

router.use("/users", usersRoutes);

module.exports = router;
```

```javascript
"use strict";

const router = require("express").Router();
const logger = require("winston");

router.route("/")
    .get((req, res, next) => {});

module.exports = router;
```

```javascript
"use strict";

const router = require("express").Router();
const logger = require("winston");

/*
 * /api/posts/     GET    - READ ALL
 * /api/posts/     POST   - CREATE
 * /api/posts/:id  GET    - READ ONE
 * /api/posts/:id  PUT    - UPDATE
 * /api/posts/:id  DELETE - DELETE
 */

router.route("/")
    .get((req, res, next) => {})
    .post((req, res, next) => {});

router.route("/:id")
    .get((req, res, next) => {})
    .put((req, res, next) => {})
    .delete((req, res, next) => {});

module.exports = router;
```

```javascript
"use strict";

exports.all = (req, res, next) => {
    res.json({});
};

exports.post = (req, res, next) => {
    res.json({});
};

exports.get = (req, res, next) => {
    res.json({});
};

exports.put = (req, res, next) => {
    res.json({});
};

exports.delete = (req, res, next) => {
    res.json({});
};
```

```javascript
router.route("/")
    .get(controller.all)
    .post(controller.post);

router.route("/:id")
    .get(controller.get)
    .put(controller.put)
    .delete(controller.delete);
```