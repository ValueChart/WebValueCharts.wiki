
## File Structure

The root directory of Web ValueCharts (WVC) contains five additional directories and many files. Three of the directories are self explanatory: "client/" contains the source files for the client application, "server/" contains the source code for WVC' custom server, and "test/" contains files for testing for both the client and server. The files in the root directory are less clear. The majority are used to configure various tools, with only "index.html" and "WebValueCharts.ts" being actual application source files. What follows is an annotated list of the root directory's contents. 

    WebValueCharts		- The application's root directory.
             ========== SOURCE FILES ==========
      aot/                  - The output of Angular's ahead-of-time compiler. 
      client/	        - The directory that contains source files for the client-side application.
      server/	        - The directory that contains source files for the server-side application.
      test/  		- The directory that contains all of WVC' tests. 
      node_modules/  	- The directory that contains WVC external dependencies, including type files.
      WebValueCharts.ts	- The main file for WVC' custom server. 
      index.html		- The index file for the client-side that is sent to users' browsers to start the application.
             ========== PROJECT CONFIGURATION FILES ==========
      .gitignore		- The config file that sets which source files Git should automatically ignore.
      README.md		- The README file for Github. The contents are displayed on the WVC repository page.
      package.json		- The manifest file for NPM.
      systemjs.config.js    - The configuration file for SystemJS.
      systemjs-angular-loader.js     - A shim that allows Karma to use SystemJS to load files while testing.
      tsconfig.json 	- The config file for the TypeScript compiler.
      gulpfile.js           - A set of gulp tasks for hosting and testing the application.
             ========== TEST CONFIGURATION FILES ==========
      test.html             - The index file used when executing tests on the continuous integrations server.
      circle.yml            - The configuration file for CircleCI (the continuous integration server).
      karma-test-shim.js    - Another shim that allows Karma to use SystemJS.
      karma.conf.js         - The configuration file for Karma, the project's unit test runner.
      protractor.conf.js    - The configuration file for Protractor, the project's end-to-end testing framework.
             ========== AOT COMPILER FILES ==========
      tsconfig-aot.json     - The configuration file for the Angular ahead-of-time (AOT) compiler.
      rollup-config.js      - The configuration file for Rollup, the bundling tool used with Angular's AOT compiler.


### The Client Directory

The client directory is intended to contain all of the client-side application's source files with the exception of "index.html". It is divided into two main directories called "vendors/" and "resources/". "vendors/" contains client-side dependencies managed by Bower, while "resources/" contains applications source files. What follows is an annotated list of the "client/" directory's contents.


	client/					- The directory for all client-side application files.
	    data/ 				- The directory for holding client data files. It holds XML ValueCharts.
	    images/				- The directory for holding any image files the client requires. 
	    styles/ 				- The directory for holding the client application's CSS styles.
	    src/ 				- The directory for all of the TypeScript source code classes.
	      app/				- The directory for the app module. The app module composes the aspects of the client.
	        components/			- Contains the app module's component classes. Components implement composable elements of the UI.
            components.ts                   - An index file that exports the contents of components/.
	        guards/			        - Contains the app module's guards classes. Guards control navigation inside the app.
            guards.ts                       - An index file that exports the contents of guards/.
	        http/			        - Contains the app module's http classes, which implement methods for asynchronous calls to the server.
            http.ts                         - An index file that exports the contents of http/.
	        services/			- Contains the app module's service classes. Services are utilities or state containers.
            services.ts                     - An index file that exports the contents of services/.
	        utilities/			- The directory for the app module's utility classes.
            utilities.ts                    - An index file that exports the contents of utilities/.
	        app.module.ts 			- The declaration file for the app module.
	        app.routes.ts 			- The TS file that initializes the application's main client-side router.
	      ValueChartVis 		        - The directory for the ValueChart Visualization's module.
	        definitions/ 			- Contains the module's definition classes, which contain CSS class names for the renderers.
            definitions.ts                  - An index file that exports the contents of definitions/.
	      	services/			- Contains the module's service classes.
            services.ts                     - An index file that exports the contents of services/.
            directives/			- Contains the ValueChartVis module's directive classes. Directives programmatically create/interact with UI elements.
            directives.ts                   - An index file that exports the contents of directives/.
            interactions/			- Contains the module's interaction classes. These classes implement visualization interactions.
            interactions.ts                 - An index file that exports the contents of interactions/.
            renderers/			- Contains the module's renderer classes. Renderers create and display visualizations. 
            renderers.ts                    - An index file that exports the contents of renderers/.
            services/			- Contains the module's service utility classes. ValueChartVis utilities are for manipulating data and configuring renderers.
            services.ts                     - An index file that exports the contents of services/.
	        ValueChartVis.module.ts 	- The declaration file for the ValueChartVis module.
          model/                            - The directory containing ValueChart data model classes.
          types/                            - The directory containing custom type declarations.
          app.ts                            - An index file that exports the contents of app/.
          ValueChartVis.ts                  - An index file that exports the contents of ValueChartVis/.
          model.ts                          - An index file that exports the contents of model/.
          types.ts                          - An index file that exports the contents of types/.
        main.ts 				- The main file for the client-side application.
        main.production.ts                  - The main file that the ahead-of-time compiler uses to generate the client bundle.
        build.js                            - The client bundle generated by the ahead of time compiler and Rollup.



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
	  	  utilities/ 	- The directory for WVC' client-side utility tests.
                  ValueChart/   - The directory for WVC' client-side ValueChart visualization tests.
	  	e2e/		- The directory for WVC' end-to-end protractor tests.
	  server/
	  	routes/		- The directory for WVC' server-side route tests. 
	  testData/		- The directory that holds any data files required for testing.
	  utilities/		- The directory that holds any utilities functions useful for testing.
	  reports/              - The directory that holds the automatically generated testing reports.


## File Suffixes

Filename suffixes are used throughout WVC to indicate files' contents. The following is a list of file suffixes used by the project and their meanings.

- .module	- A module definition file.
- .component	- A component class. Components implement composable UI elements with templating and two-way data binding.
- .template	- A HTML file associated with a component class. It defines the Components UI.
- .http		- A class that implements asynchronous methods for communicating with the server.
- .guard	- A specialized kind of service that controls user navigation to/from components.
- .directive	- A directive class. Directives define special DOM elements that can manipulate the UI programmatically.
- .service 	- A service class. Services act as both utility classes as well as state containers.
- .renderer	- A renderer service class. Renderers are a special kind of service that use d3 to construct and render visualizations.
- .interaction	- An interaction service class. Interactions are a special kind of service that implement a visualization interaction.
- .parser	- A utility class for parsing XML or JSON.
- .encoder	- A utility class for encoding other classes into XML or JSON.
- .definitions	- A specialized service that holds CSS class names as public fields.
- .routes	- A route definition file. This defines resource routes for the server or client-side routes via Angular routing depending on the context.
- .test		- A test file. 

