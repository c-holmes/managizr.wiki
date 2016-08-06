Welcome to the managizer-redux wiki! This doc is used primarily to help reinforce my learning by writing things down as I encounter them.

**Setup devServer.js and configure Webpack**
* Make Sure webpack config is there
* Make sure you have all the right transpile dependencies, include .babelrc

Notes: If you get events.js throw er; // Unhandled 'error' event, it's probably because you already have a something listening on that same port.

**Configure Webpack to use SASS**
* add the following npm packages: css-loader, node-sass, sass-loader, style-loader

**Setup the Components**
* ProjectPanel - Displays the data
* AdminPanel - Edit Overall data

**Adding a Store**
* rather then holding our state in a component state, we hold our state in a store (one giant Object)

**Adding Actions & Action Creators**
* action - something that happens in your application (add, edit, delete)
* a dispatched action - includes two things: type of action, payload of information on what specifically happened

**Adding Reducers**
* reducers handle the updating of state in our store 
* reducers take in two things, the action (info about what happened) and a copy of current state


**TODO**
* Save Styles to a file instead of inline
