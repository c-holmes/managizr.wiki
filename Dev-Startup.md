##Local Development Environment
###Bootup Mongodb
```
cd /Users/chrisholmes/data/db
sudo mongod
```

###Bootup Webpack
In devServer.js make sure this line is not commented out
```
mongoose.connect('mongodb://localhost/managizer'); 
```
Then Run `npm start`

###Bootup MongoShell (not required)
when mongodb is booted.
```
mongo
```

##Docker Development Environment
In devServer.js make sure this line is not commented out
```
mongoose.connect("mongodb://mongo:27017");
```
Then Run `docker-compose up --build`