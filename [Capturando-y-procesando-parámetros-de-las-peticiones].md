curl http://localhost:3000/api/users/1 

exports.get = (req, res, next) => {
    logger.info(req.params.id);
    res.json({ "_id": req.params.id });
};

curl http://localhost:3000/api/users --data '{ "id": 1, "name": "Pedro Perez" }'

exports.post = (req, res, next) => {
    logger.info(req.body);
    res.json(req.body);
};

npm install body-parser

const bodyParser = require('body-parser');

// parse application/x-www-form-urlencoded 
app.use(bodyParser.urlencoded({ extended: false }));
// parse application/json 
app.use(bodyParser.json());

curl http://localhost:3000/api/users --data '{ "id": 1, "name": "Pedro Perez" }'

exports.all = (req, res, next) => {
    res.json([
        { "_id": 1, "name": "Pedro Perez" },
        { "_id": 2, "name": "Juan Perez" }
    ]);
};

https://www.npmjs.com/package/body-parser