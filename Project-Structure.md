
### Project Structure
#### The App Directory and It's Contents:

    app
     |--index.html
     |--main.ts
     |--resources/
         |--components/
         |--data/
         |--images/
         |--model/
         |--styles/
     |--vendors/
         |--bootstrap/
         |--d3/
         |--jquery/

- app/ is the directory for the front end of the web application.
- app/resources/ is the directory for the resources we create (be it code, data, anything)
- app/resources/components/ is the directory for holding Angular 2.0 components. Components are main pieces used to construct web applications in Angular 2.0. The consist of a HTML template linked to a TypeScript class, and optionally a stylesheet as well. 
- app/resources/data/ is the directory for holding whatever data files we may generate or need.
- app/resources/images/ is the directory for holding any image files the front-end might depend on. 
- app/resources/model/ is the directory for holding the TypeScript implementations of our model. It is a good idea to keep this separate from the Angular 2.0 components as they serve very different purposes.
- app/resources/styles/ is the directory for holding any global (non-component) stylesheets we may need.
- app/vendor/ is the directory for front-end dependencies (libraries, plugins, etc). These dependencies are managed by Bower (see below).
- app/vender/ currently contains three hard dependencies: 
  1. Bootstrap: A library of pre-configured CSS and html for building reactive UI's (reactive in that they respond to changing screen sizes).
  2. d3: aka Data Drive Documents, d3 is a library for generating SVG based on data sets.
  3. jquery: One of the most important libraries in web development, JQuery provides selectors and functions to navigating and manipulating the DOM. Used by ~60% of websites today.


#### node_modules/ and typings/

 - node_modules/ contains two types of dependencies: development dependencies and regular dependencies. 
  1. Development dependencies are packages that we are relying on **during** development only. Production builds will not contain these dependencies. Examples of these dependencies are: lite-server, typescript, and typings.
  2. Regular dependencies that we will rely on both in development and production. A good example is Angular 2.0's various packages that are in node_modules/ (mainly because bower does not have a registry for Angular 2.0), and will be needed for any production builds.

 - typings/ contains TypeScript typing files (.d.ts extensions) that are required for the TypeScript compiler to properly compile our project and it's dependencies. Only typing files for JavaScript libraries that we depend on which **do not** have typing files provided with their distribution are kept in typings. Angular 2.0 provides all of the necessary typing files with their distribution, so there are no angular typing files in typings/


#### Configuration Files

- package.json configures npm, which manages our NodeJS dependencies (and in this odd case, Angular 2.0).
- bower.json configures bower, which manages our front-end only dependencies (d3, boostrap, jquery)
- systemjs.config.js contains the SystemJS configuration and component mapping code. This code could have been placed in index.html, but it is cleaner to have it in it's own file. SystemJS is the module loader that Angular 2.0 is preconfigured to work with.
- tsconfig.json is the configuration file for the TypeScript compiler. It allows us to set compilation tags, avoid compiling certain folders, and compile the whole project at once using 'tsc'.
- typings.json configures Typings, which is the TypeScript typing file manager we are using during development.
- .gitignore configures git to ignore files and folders are automatically so that they are not accidentally added to the repository (and so they aren't annoyingly displayed by every git status, or included by every git add -A).
- .bowerrc to configure the default folder that bower installs dependencies to. This is app/vendors/.
- bs-config.js is a configuration file for lite-server. It is needed to fix an issue where lite-server does not correctly identify app/index.html as the index file of the application.


