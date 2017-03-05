###Mongo Shell Commands
* create a collection in a db - `db.createCollection("COLLECTION-NAME")`
* insert data into collection - `db.collection.insert({DATA-HERE})`
* insert multiple data objs into collection
```
db.properties.insert(
   [
     { _id : "1484268136164", slug : "name", name : "Name", type : "text", placeholder : "Enter A Project Title", order : "1"},
     { _id : "1484268136165", slug : "developer", name : "Developer", type : "text", placeholder : "Enter A Developer", order : "2" },
     { _id : "1484268136166", slug : "dateStart", name : "Start Date", type : "text", placeholder : "Enter A Starting Date", order : "3" }
   ]
)
```
* remove a collection - `db.collection.drop()`
* remove a obj - `db.collection.remove({"_id":ID})`
* update a obj in the shell
```
db.accounts.update(
	{"email":"chris.holmes@gmail.com"},
	{
		$set: {
			"properties" : [
			  { slug : "name", name : "Name", type : "text", placeholder : "Enter A Project Title", order : "1"},
			  { slug : "developer", name : "Developer", type : "text", placeholder : "Enter A Developer", order : "2" },
			  { slug : "dateStart", name : "Start Date", type : "text", placeholder : "Enter A Starting Date", order : "3" }
			]
		}
	}
)
```

###Docker Commands
* `docker ps`
 * shows running containers
* `docker ps -a`
 * shows all containers
* `docker-compose build` & `docker-compose up` (shorthand `docker-compose up --build`)
 * build and run a docker-compose.yml file
* `docker rmi $(docker images -f dangling=true -q)`
 * removes all dangling images (non-tagged images)