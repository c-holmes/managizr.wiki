###To get Mongodb Up & Running
* Go to /data/db
`sudo mongod`
* To use the Mongo Shell (When Mongodb is running)
`mongo`
* Inorder for this app to run there must be a db called managizer, in the mongo shell
`use managizer`
* Inorder for projects to save in the managizer app, there also had to be properties, insert the following command
```
db.properties.insert(
   [
     { slug : "name", name : "Name", type : "text", placeholder : "Enter A Project Title", order : "1"},
     { slug : "developer", name : "Developer", type : "text", placeholder : "Enter A Developer", order : "2" },
     { slug : "dateStart", name : "Start Date", type : "text", placeholder : "Enter A Starting Date", order : "3" }
   ]
)
```

###Get Managizer Up and running
* run `npm start` in the root path of the app folder