
## File Structure

The root directory of Web ValueCharts (WVC) contains five additional directories and many files. Three of the directories are self explanatory: "client/" contains the source files for the client application, "server" contains the source code for WVC' custom server, and "test/" contains files for testing for both the client and server. The last two directories, "node_modules/" and "typings", are used by NPM and Typings respectively to hold the dependencies they manage. The files in the root directory are less clear. The majority are used to configure various tools, with only "index.html" and "WebValueCharts.ts" being actual application source files. What follows is an annotated list of the root directory's contents. 

    WebValueCharts		- The application's root directory.
      client/	        - The directory that contains source files for the client-side application.
      server/	        - The directory that contains source files for the server-side application.
      test/  		- The directory that contains all of WVC' tests. 
      node_modules/  	- The directory that contains WVC' NPM dependencies.
      .gitignore		- The config file that sets which source files Git should automatically ignore.
      README.md		- The README file for Github. The contents are displayed on the WVC repository page.
      WebValueCharts.ts	- The main file for WVC' custom server. 
      index.html		- The index file for the client-side that is sent to users' browsers to start the application.
      package.json		- The manifest file for NPM.
      systemjs.config.js    - The configuration file for SystemJS.
      systemjs-angular-loader.js     - A shim that allows Karma to use SystemJS to load files while testing.
      tsconfig.json 	- The config file for the TypeScript compiler.
      gulpfile.js           - A set of gulp tasks for hosting and testing the application.
      karma-test-shim.js    - Another shim that allows Karma to use SystemJS.
      karma.conf.js         - The configuration file for Karma, the project's unit test runner.
      protractor.conf.js    - The configuration file for Protractor, the project's end-to-end testing framework.


### The Client Directory

The client directory is intended to contain all of the client-side application's source files with the exception of "index.html". It is divided into two main directories called "vendors/" and "resources/". "vendors/" contains client-side dependencies managed by Bower, while "resources/" contains applications source files. What follows is an annotated list of the "client/" directory's contents.


	client/					- The directory for all client-side application files.
	  resources/				- The directory for all client-side source files.
	    data/ 				- The directory for holding client data files. It holds XML ValueCharts.
	    images/				- The directory for holding any image files the client requires. 
	    model/ 				- The directory for all of the TypeScript data model classes.
	    modules/				- Contains one directory for each of the client's modules. 
	      app/				- The directory for the app module. The app module composes the majority of the client.
	        components/			- Contains the app module's component classes. Components implement composable elements of the UI.
	        directives/			- Contains the app module's directive classes. Directives programmatically alter the UI.
	        interactions/			- Contains the app module's interaction classes. Interactions implement visualization interactions.
	        renderers/			- Contains the app module's renderer classes. Renderers create and render visualization elements.
	        services/			- Contains the app module's service classes. Services are utilities or state containers.
	        app.module.ts 			- The declaration file for the app module.
	        app.routes.ts 			- The TS file that initializes the application's main client-side router.
	      create 				- The directory for the create module. The create module is responsible for ValueChart creation.
	        components/ 			- Contains the app module's component classes. Components implement composable elements of the UI.
	      	services/			- Contains the create module's service classes. Services are utilities or state containers.
	        create.module.ts 		- The declaration file for the create module.
	        Create.routes.ts 		- The TS file that intializes the create module's sub-router.
	      utilities/			- The directory for the utilities module that has classes used by both the app and create modules.
	        classes/			- Contains all utility classes that belong to the utilities module.
	        directives/			- Contains the utilities module's directive classes. Directives programmatically alter the UI.
	        rxjs-operators.ts  		- A TS file that can be imported to import useful RxJS operates all at once.
	        utilities.module.ts 		- The declaration file for the utilities module.
	    styles/ 				- The directory for holding the client application's CSS styles.
	    types/				- The directory for holding TypeScript types for the client application.
	  vendors/				- The directory for all client-side dependencies (except for Angular 2).
	  main.ts 				- The main file for the client-side application.



### The Server Directory

The server directory is much smaller than the client directory because WVC much delegates much of the functionality traditionally handled by servers to its client-side application. The WVC server is lightweight as a result. What follows is an annotated list of the "server/" directory's contents.

	server/						- The directory for all server-side application files.
	  routes/					- The directory for all route definition files.
	 	Host.routes.ts				- The definition file for the Host WebSocket route.
		Index.routes.ts				- The definition file for the application's default route.
		Users.routes.ts				- The route definition file for application User resources.
		ValueCharts.routes.ts 			- The route definition file for ValueChart resources.
		ValueChartsUsers.routes.ts		- The route definition file for ValueChart user resources.
	  utilities/					- The directory for all server-side application utilities.
	  	auth.ts					- The TS file that defines authentication functions for use with PassportJS.
		HostConnections.ts 			- The TS file that contains active Host Connections for ValueChart hosting.
		HostEventEmitters.ts 			- The TS file that defines and contains event emitters for ValueChart hosting.


### The Test Directory

The Test directory contains all testing code for the application. What follows is an annotated list of the "test/" directory's contents.

	test/			- The parent directory for both client and server application tests.
	  client/   		- The directory for client application tests.
		unit/      	- The directory for client application unit tests run with Karma.
	  	  model/	- The directory for WVC' data model tests. 
	  	  utilities/ 	- The directory for WVC' client-side utility tests. These test are are currently disabled.
	  	e2e/		- The directory for WVC' end-to-end protractor tests.
	  server/
	  	routes/		- The directory for WVC' server-side route tests. 
	  testData/		- The directory that holds any data files required for testing.
 

- test/model/ contains the unit tests for the model classes in app/resources/model. These tests are to insure that the data model is implemented properly and should be very thorough. 
- test/services/ contains the unit tests for the Angular services in app/resources/services. 


## File Suffixes

Filename suffixes are used throughout WVC to indicate files' contents. The following is a list of file suffixes used by the project and their meanings.

- .module	- A module definition file.
- .component	- A component class. Components implement composable UI elements with templating and two-way data binding.
- .directive	- A directive class. Directives define special DOM elements that can manipulate the UI programmatically.
- .service 	- A service class. Services act as both utility classes as well as state containers.
- .renderer	- A renderer service class. Renderers are a special kind of service that use d3 to construct and render visualizations.
- .interaction	- An interaction service class. Interactions are a special kind of service that implement a visualization interaction.
- .routes	- A route definition file. This defines resource routes for the server or client-side routes via Angular routing depending on the context.
- .test		- A test file. 

