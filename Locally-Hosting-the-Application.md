
Web ValueCharts (WVC) is a web application and cannot be run directly like a desktop application for Windows, MacOS or Linux. It must be hosted on a server instead. The server, also referred to as the backend, sends application files to users' browsers, maintains saved resources on a database, and allows for communication between different users. The files sent to users' browsers make up the ValueCharts client, or frontend, and define what a user sees and interacts with. WVC has a lightweight server and a large client developed in the style of one-page applications. Please see the [Project Architecture] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Architecture) page for more information about the client-server architecture used by WVC.

It is possible to host a web application locally, or in a production environment. Hosting locally refers to creating a temporary web server on a machine being used for development. Local servers are generally accessible from the local machine only (with some exceptions) and are easy to shutdown and restart. Hosting a web application in a production environment means hosting it on a dedicated server that is generally accessible to the public web by a URL (once again there are exceptions). Production environment servers are usually difficult to set up hard to shutdown, restart, or update. This page deals only with hosting WVC locally. Please see [Deploying Updates] (https://github.com/ValueChart/WebValueCharts/wiki/Deploying-Updates) for information about updating the WVC production server.

WVC's clear distinction between the server and client makes it possible to host just the application's client, or to host both its server and client. 


## Hosting the Client

Hosting the client essentially involves creating a server that only serves files to users' browsers. It is useful to host only the WVC client when doing work that does not require communication between users or management of server-side resources. None of the server side functionality that has been implemented as a part of WVC will be available when hosting just the client. Hosting and joining ValueCharts, saving ValueCharts, logging into permanent accounts, and viewing and retrieving saved ValueCharts will all be impossible and potentially cause errors.

Serving only the client does have significant advantages despite losing access WVC's custom server implementation. It allows changes to WVC's typescript source files to be detected, compiled, and then injected into the local server automatically by using the TypeScript compiler in watch mode and a special NodeJS server. The server is called **lite-server** and is essentially a wrapper around a much bigger tool called **BrowserSync** in order to make it suitable for development work on clients. Use the following command to host just the client:

    npm run-script client

This will start up **lite-server** and compile the WVC TypeScript source files at the same time. **lite-server** will fail to start if there are any compilation errors. As mentioned above, the command also starts a watch on all typescript files. and triggers recompilation if any changes are found. Typescript files can then be be edited and recompiled without manually using the "tsc" command. **lite-server** detects when recompilation finishes by watching the compiled JavaScript files for changes. It will inject the new JavaScript files into the server and trigger a web page reload when this happens.

It is important to realize that compilation warnings and errors are only shown during the very first compilation that occurs while **lite-server** is being started. They will not be displayed once lite-server is running.

Please see this [page] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#lite-server) for more information about **lite-server**.

## Hosting the Client and the Server

It best to host the entire WVC application in most development situations. This can be done using the commands:

    tsc
    npm start

This command will locally host the entire WVC application using its custom server implementation and gives access to all of WVC's features. The server implementation is started and run using the NodeJS environment. However, it does not start the TypeScript compiler in watch mode and it will not provide auto-injection of compiled changes. Changes to the application, especially the server, will need to be loaded by killing the server process and re-running the above commands. The time required to stop the old server instance, compile the TypeScript source files, and then start a new server instance can be significant and slows down development work. Avoiding such delays is the main advantage of locally hosting just the application's client.

