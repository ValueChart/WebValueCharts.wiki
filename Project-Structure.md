
### Project Structure

#### The ValueChart and GroupValueChart Data Models:

The UML diagrams of the data models can be seen in the shared Google Photos Album [here](https://goo.gl/photos/xxMhyS8w9uvZ5QVm6).

Please see the in-progress Google document [here](https://docs.google.com/document/d/1xjCO1DEtAFv3aOU-BXmaz-w-SRU_BzMqsIfsw4yOrOk/edit) for more information about the data models and their design. This document also contains up-to-date UML diagrams of the models.


#### The App Directory and It's Contents:

    app
     |--index.html
     |--main.ts
     |--resources/
         |--components/
         |--data/
         |--directives/
         |--images/
         |--interactions/
         |--model/
         |--renderers/
         |--services/
         |--styles/
         |--utilities/
     |--vendors/
         |--bootstrap/
         |--d3/
         |--jquery/

- app/ is the directory for the front end of the web application.
- app/resources/ is the directory for the resources we create (be it code, data, anything)
- app/resources/components/ is the directory for holding Angular 2.0 components. Components are main pieces used to construct web applications in Angular 2.0. The consist of a HTML template linked to a TypeScript class, and optionally a stylesheet as well. 
- app/resources/data/ is the directory for holding whatever data files we may generate or need.
- app/resources/directives/ is the directory for holding Angular 2.0 directives. Directives are special html elements or attributes that affect the DOM in some prescribed way. We use directives to organize and manage our renderers, which contain create the SVG graphics we use.
- app/resources/images/ is the directory for holding any image files the front-end might depend on. 
- app/resources/interactions/ is the directory for holding implementations of ValueChart interactions. It is analogous to the renderers directory, but instead of holding logic for displaying a ValueChart, it contains logic for interacting with one.  
- app/resources/model/ is the directory for holding the TypeScript implementations of our model. It is a good idea to keep this separate from the Angular 2.0 components as they serve very different purposes.
- app/resources/renderers/ is the directory for holding renderers. Renderers are TypeScript files that contain a single class with the d3 logic needed to create and render a specific plot or graphic. For example, the objective summary chart of a ValueChart is rendered by SummaryChartRenderer in SummaryChart.renderer.ts.
- app/resources/services/ is the directory for holding Angular 2.0 services. Angular services are TypeScript classes generally treated as singletons and dependency injected wherever they are needed. The are generally used either for storing state that must be maintained across multiple Angular components or for holding utility classes that could be needed across the application.
- app/resources/styles/ is the directory for holding any global (non-component) stylesheets we may need.
- app/resources/utilities/ is a catch all directory for classes that serve purposes that are not within the scope of the other directories, and that are used across the application.
- app/vendor/ is the directory for front-end dependencies (libraries, plugins, etc). These dependencies are managed by Bower (see below).
- app/vender/ currently contains three hard dependencies: 
  1. Bootstrap: A library of pre-configured CSS and html for building reactive UI's (reactive in that they respond to changing screen sizes).
  2. d3: aka Data Drive Documents, d3 is a library for generating SVG based on data sets.
  3. jquery: One of the most important libraries in web development, JQuery provides selectors and functions to navigating and manipulating the DOM. Used by ~60% of websites today.


#### test/

- The test directory is intended to contain all testing code for the application. This includes unit tests, and end-to-end tests. 
- test/model/ contains the unit tests for the model classes in app/resources/model. These tests are to insure that the data model is implemented properly and should be very thorough. 
- test/services/ contains the unit tests for the Angular services in app/resources/services. 


#### node_modules/ and typings/

 - node_modules/ contains two types of dependencies: development dependencies and regular dependencies. 
  1. Development dependencies are packages that we are relying on **during** development only. Production builds will not contain these dependencies. Examples of these dependencies are: lite-server, typescript, and typings.
  2. Regular dependencies that we will rely on both in development and production. A good example is Angular 2.0's various packages that are in node_modules/ (mainly because bower does not have a registry for Angular 2.0), and will be needed for any production builds.

 - typings/ contains TypeScript typing files (.d.ts extensions) that are required for the TypeScript compiler to properly compile our project and it's dependencies. Typing files should be thought of as TypeScript declarations for JavaScript packages that are required for the compiler to not through type checking and variable declaration warnings. Only typing files for JavaScript libraries that we depend on which **do not** have typing files provided with their distribution are kept in typings. Angular 2.0 provides all of the necessary typing files with their distribution, so there are no angular typing files in typings/


#### Configuration Files

- package.json configures npm, which manages our NodeJS dependencies (and in this odd case, Angular 2.0).
- bower.json configures bower, which manages our front-end only dependencies (d3, boostrap, jquery)
- systemjs.config.js contains the SystemJS configuration and component mapping code. This code could have been placed in index.html, but it is cleaner to have it in it's own file. SystemJS is the module loader that Angular 2.0 is preconfigured to work with.
- tsconfig.json is the configuration file for the TypeScript compiler. It allows us to set compilation tags, avoid compiling certain folders, and compile the whole project at once using 'tsc'.
- typings.json configures Typings, which is the TypeScript typing file manager we are using during development.
- .gitignore configures git to ignore files and folders are automatically so that they are not accidentally added to the repository (and so they aren't annoyingly displayed by every git status, or included by every git add -A).
- .bowerrc to configure the default folder that bower installs dependencies to. This is app/vendors/.
- bs-config.js is a configuration file for lite-server. It is needed to fix an issue where lite-server does not correctly identify app/index.html as the index file of the application.
- karma.conf.js configures Karma, which is the test runner that the application is using. kara.conf.js specifies the locations of the test files that are to be run, and lists the frameworks this tests should be run with, the pre-processors we are using, and any extra tools we might want (like code coverage, etc).
- webpack.config.js configures WebPack. The configuration in this file is unlikely to change as it simply specifies the types of files that should be packaged (.js, .ts, etc), and how to package them ([ts-loader](https://github.com/TypeStrong/ts-loader)).