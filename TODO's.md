Current WIP
* Create a Select Type (nice select)
* Create a Date Type (find a react datepicker)
* Fix if nothing saved on initial account create, account doesn't work
* Create ability to edit project order

Next on the docket
* git deploy hooks to digital ocean
* Use Browser Internal Memory to save account and user name
* authentication in mongodb
* creating different property types (select, radio, text, date)
* make sure slug is unique (does it matter?)
* set order automatically
* date picker
* project list sortby date, sortby alphabet
* filters
* templates - starter properties and dummy projects, verified by occupation
* Account Settings Tab
 * add ability delete account
  * make it so a user cannot create an already created account
* Create tracking tools per project
 * Project Meta Data - Date Created, How Many Times Changed, ect.

Issues
* Couldn't delete an account's project, fixed by updating my Account schema to use Sub-document Schema for Projects.
 * When using the correct sub-document schema you can use methods like id(), which searches through an array of objects for the matching id.
* Fix order by function - not sorting correctly, issue is that we are sorting by object, should not use Object.keys to display actual properties or projects, because the sort order will always be limited to the order of the object keys. I was trying to order by array then pass that sorted array into an object, but chrome was auto sorting the object based off the numerical properties (i.e. I want {2:0,1:1,3:2} but it would auto sort to {1:1, 2:0, 3:2}). Ended up fixing it by just mapping the propertyOrderArray to the function.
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

* auto add order
* add icon set
* update other sort options to sort and render out same as select Option (use obj instead of array)
* make columns draggable
* http://react-dnd.github.io/react-dnd/examples-sortable-simple.html
* create admin toolbar
* filter buttons on the left
* Show all
* Add Project
* Show Statuses
* acount settings on the left
* full width
* analytics
* per property (ie sites in PRJDEV)
* edit styling
* hide duplication (grey out the other stuff)
* Active Project, Complete Project List, TBD Project List

