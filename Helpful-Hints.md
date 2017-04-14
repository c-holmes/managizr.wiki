## fetchData(apiRoute) - action 
* Thunk middleware knows how to handle functions. It passes the dispatch method as an argument to the function, thus making it able to dispatch actions itself. Basically allows you to write action creators that return a function instead of an action.
* First dispatch: the app state is updated to inform that the API call is starting.
* The function called by the thunk middleware can return a value, that is passed on as the return value of the dispatch method.
* In this case, we return a promise to wait for. This is not required by thunk middleware, but it is convenient for us.
* In a real world app, you also want to catch any error in the network call.
* More info on Asnyc Actions - http://redux.js.org/docs/advanced/AsyncActions.html

## Mongoose
* Schema has been set `strict:false` in the Project model. This adds support for large unstructured data streams. This allows the user to save whatever properties they need, no need to specify schema.
* Saving Accounts, Properties, Projects, and Property Select Options
  * Using .update() to save Properties & Projects
    * Account.update({conditions},{update},{options},{callback})
    * use $ to implicitly select the correct array key
    * you can't use the $ operator more than once per key, that's we are using findById to save Property Select Options
  * Using .findById() to save Accounts and Property Select Options
    * This is a huge performance bottle neck as the update takes a lot of time

## Adding a New State Property
* default state is called store.js, but to add to the default state, update reducers > index.js
* also make sure to add in mapStateToProps function in App.js
* Any state updates will need to be made through that state's reducer

## Accounts State
* Accounts state is an array of all the managizer account objs. Each account obj has the props: id, email, projects, properties.
* email is used to get the account id, which is then used to fetch that account's property & project state 

## Project & Properties State
* project and properties state is pulled from a db on signin using the fetchAccountData thunk

## Connecting Mongo Data to local Host(Mac) db files 
```
version: "2"
services:
  app:
    build: .
    ports:
      - "7770:7770"
    links:
      - mongo
  mongo:
    image: mongo
    volumes:
      - /Users/chrisholmes/data/mongodb/db:/data/db
    ports:
      - "27017:27017"

```