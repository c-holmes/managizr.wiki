##Mongo Commands
* create a collection in a db - `db.createCollection("COLLECTION-NAME")`
* insert data into collection - `db.collection.insert({DATA-HERE})`
* insert multiple data objs into collection
```
db.properties.insert(
   [
     { slug : "name", name : "Name", type : "text", placeholder : "Enter A Project Title", order : "1"},
     { slug : "developer", name : "Developer", type : "text", placeholder : "Enter A Developer", order : "2" },
     { slug : "dateStart", name : "Start Date", type : "text", placeholder : "Enter A Starting Date", order : "3" }
   ]
)
```
* remove a collection - `db.collection.drop()`
* remove a obj - `db.collection.remove({"_id":ObjectID("45324389520ffd93")})`
