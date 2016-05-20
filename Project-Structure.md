
### Project Structure

The project structure looks like this (ignoring .js and .js.map files):



#### The App Directory and It's Contents:

- app/ is the directory for the front end of the web application.
- app/resources/ is the directory for the resources we create (be it code, data, anything)
app/vendor/ is the directory for front-end dependencies (libraries, plugins, etc). These dependencies are managed by Bower (see below).
- app/resources/components/ is the directory for holding Angular 2.0 components. Components are main pieces used to construct web applications in Angular 2.0. The consist of a HTML template linked to a TypeScript class, and optionally a stylesheet as well. 
- app/resources/data/ is the directory for holding whatever data files we may generate or need.
- app/resources/images/ is the directory for holding any image files the front-end might depend on. 
- app/resources/model/ is the directory for holding the TypeScript implementations of our model. It is a good idea to keep this separate from the Angular 2.0 components as they serve very different purposes.
- app/resources/styles/ is the directory for holding any global (non-component) stylesheets we may need.



### Tools the Project is Using


### Configuration Files

 - add package.json to configure npm dependencies (including Angular 2.0)
 - add bower.json to configure front-end only dependencies (d3, boostrap)
 - add systemjs.config.js, which contains the SystemJS configuration and component mapping.
 - add tsconfig.json, the configuration file for the TypeScript compiler.
 - add typings.json to configure Typings, which is the TypeScript typings manager we are using.
 - add .gitignore to configure which files and folders are automatically ignored by git.
 - add .bowerrc to configure the default folder that bower install dependencies to.

***

***

***

***

***