Current WIP
* Fix order by function - not sorting correctly, I think instead of passing key, try passing _id, or passing both (Main.js and PropertyList.js)
* Autogenerate slug

Issues
* Had to change up my initial way of posting a new project/property to mongo, initially the app would create a project obj clientside, which would add a publish date as a property of the project obj, then post this obj to mongodb. Once a sucessful post had occured and a _id created, the app would then get the _id from mongo and push to a new state. Issue here was that it wasn't actually pushing to state right away, that project would only get the _id once another get request was made. Read the below from a ReactGo comment on github, decided to just create _id clientside and send. 

>We're going with the optimistic updates approach, so we create the id on the clientside -> send the request and update the view. Waiting for the server to respond with the mongodb _id generated will be a bad experience for the user imo.
So we're assuming that the update is successful first, and only update the UI to reflect the error if the request fails (I have not added this part in).

>I think it is a bit redundant and confusing to have id and _id. My understanding is that mongodb automatically generates the _id when we insert a topic. So we could either:

>Set autoindex to false

>Replace id to become _id when sending to the server

Why is having _id in Mongo important? Inorder to have replica data-sets. TODO: read more about replica data-sets.


Future ToDo's
* create a better _id then a timestamp on the clientside
* change all localhost refs to a variable and use window.location

