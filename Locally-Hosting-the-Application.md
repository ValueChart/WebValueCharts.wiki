
Web ValueCharts (WVC) is a web application and cannot be run directly like a desktop application for Windows, MacOS or Linux. It must be hosted on a server instead. The server, also referred to as the backend, sends application files to users' browsers, maintains saved resources on a database, and allows for communication between different users. The files sent to users' browsers make up the ValueCharts client, or frontend, and define what a user sees and interacts with. WVC has a lightweight server and a large client developed in the style of one-page applications. Please see the [Project Architecture] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Architecture) page for more information about the client-server architecture used by WVC.

It is possible to host a web application locally, or in a production environment. Hosting locally refers to creating a temporary web server on a machine being used for development. Local servers are generally accessible from the local machine only (with some exceptions) and are easy to shutdown and restart. Hosting a web application in a production environment means hosting it on a dedicated server that is generally accessible to the public web by a URL (once again there are exceptions). Production environment servers are usually difficult to set up hard to shutdown, restart, or update. This page deals only with hosting WVC locally. Please see [Deploying Updates] (https://github.com/ValueChart/WebValueCharts/wiki/Deploying-Updates) for information about updating the WVC production server.


## Hosting the Application with a Local Server

### Hosting with Incremental Compilation

**Gulp** has been used to create a simple script that locally hosts the application with change detection and injection ("watch mode"). Change detection and injection means that modifications to the client's .ts files will trigger re-compilation and re-hosting of the project automatically. This is extremely convenient for development. The following **gulp** tasks have been defined:

    gulp            - Compiles the project and then starts a local server in watch mode.
    gulp start      - The same as above.

An **NPM** alias for these commands has also been created. Executing 'npm start' will achieve the same result and may be more familiar to some developers.

### Hosting without Incremental Compilation 

It is sometimes best to host the application without incremental compilation. This can be done using the commands:

    tsc
    node WebValueCharts.js

This command will locally host the entire WVC application using its custom server implementation and gives access to all of WVC's features. The server implementation is started and run using the NodeJS environment. However, it does not start the TypeScript compiler in watch mode and it will not provide auto-injection of compiled changes. Changes to the application, especially the server, will need to be loaded by killing the server process and re-running the above commands. The time required to stop the old server instance, compile the TypeScript source files, and then start a new server instance can be significant and slows down development work. Avoiding such delays is the main advantage of starting the server in watch mode using **gulp**.

