Web ValueChart's (WVC) has a simple server. The server fulfills two roles:
1. Serving static files to the client.
2. Providing URIs to the client so that it may manage resources stored in the database.

The server does not do anything else. It does not respond to changes in client URLs because WVC uses client-side routing. It doesn't do any templating since WVC is build on Angular. The server **only** handles RESTful requests for resources, be they static files or defined by ExpressJS Routes.

### Serving Static Files

Serving static files refers to sending source files on the server to the client. Usually this means responding to GET requests for client scripts. For instance, the index.html files makes a request for `client/build.js` when running the application in a production environment and server sends the appropriate file to the client. When running in a development environment, the client uses SystemJS to request a very large number of files stored on the server and bundles the client in the user's browser. In both cases, the server is serving static files to clients. 

File permissions must be set properly for the server to be able to send static files to clients. Files should be set to have permissions code and `644` directories should have permissions set to `755`. See this [helpful guide](https://www.linux.com/learn/understanding-linux-file-permissions) to understand what these permissions codes mean.

### Managing Database Resources

WVC' server allows the client to manage resources stored in the database through ExpressJS routes. ExpressJS routes define uniform resource identifiers (URIs) and valid HTTP verbs to which the client can send RESTful requests. It is important that these requests be RESTful. They should not:

1) Use custom HTTP verbs - only GET, PUT, POST, and DELETE are permitted.
2) Store client application state on the Server. Resources stored in the database should be not be associated with any one client instance.
3) Act like Remote Procedure Calls (RPCs). Routes are for managing **resources** - actual objects or pieces of data - and requests should not resemble calling a method on the server.

These are just the main points. [Wikipedia](https://en.m.wikipedia.org/wiki/Representational_state_transfer) has a reasonable overview with more details.

See [ExpressJS - Routing](https://expressjs.com/en/guide/routing.html) for a detailed guide on how to create custom resource routes using ExpressJS.

### The Database

WVC uses a **MongoDB** database, which is non-relational and stores documents as JSON objects. Storing documents in JSON is extremely convenient for a NodeJS server since JSON is essentially native JavaScript. It is also convenient for WVC' TypeScript client.

Please note that connecting to the MongoDB production instance from a personal machine requires adding your IP address to the server firewall's whitelist under the appropriate port. This prevents users from running the application locally and then interacting with the production database. 

See the [docs](https://docs.mongodb.com/?_ga=2.186938280.1210127050.1504136721-2085487021.1504136721) for more information about MongoDB.




