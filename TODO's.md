Current WIP
* Update property & project state when a property is added through property form
* Currently can't delete a recently created project or property

>We're going with the optimistic updates approach, so we create the id on the clientside -> send the request and update the view. Waiting for the server to respond with the mongodb _id generated will be a bad experience for the user imo.
So we're assuming that the update is successful first, and only update the UI to reflect the error if the request fails (I have not added this part in).

>I think it is a bit redundant and confusing to have id and _id. My understanding is that mongodb automatically generates the _id when we insert a topic. So we could either:

>Set autoindex to false

>Replace id to become _id when sending to the server

Future ToDo's
* create id on the clientside
* change all localhost refs to a variable and use window.location

