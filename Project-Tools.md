## Tools Used By the Web ValueCharts (WVC)

### Languages:

#### TypeScript

TypeScript is an bjected-oriented, strongly typed superset of JavaScript that is transpiled into JavaScript. TypeScript is actively developed by Microsoft, and is intended to solve many of the development and project management issues created by JavaScripts flaws. TypeScript does not replace JavaScript; it cannot be run by browser's JavaScript engines, which means it must always be compiled to JavaScript before execution. This relationship between TypeScript and JavaScript resembles that between Java and Java bytecode, where JavaScript acts as the instruction set for web browsers just as bytecode does for the Java Virtual Machine. So, instead of replacing JavaScript entirely, TypeScript becomes a higher level language **written** by developers to improve productivity. TypeScript's object-oriented paradigm, strong typing, and compile time error-checking are all intended to enhance productivity and aid refactoring.

The TypeScript compiler is what compiles TypeScript into JavaScript files that browsers can execute. TypeScript files compiled one-to-one into JavaScript files with no minification by default. Compiled files are in "strict" JavaScript (see [Strict Mode] (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)) and are optimized for speed. Comments from the TypeScript source files can be retained in the compiled files if desired. The TypeScript compiler also produces .js.map files. .js.map files specify mappings between JavaScript files and their TypeScript sources and are used by browsers to display a project's source files instead of its compiled files the developer tools resource list. The WVC' repository does not contain any compiled files (.js or .js.map) and no compiled files should ever be committed. Build artifacts do not belong in a repository.


The TypeScript compiler is configured by the tsconfig.json file in the main directory of the project. There are several important settings in the file, including "noImplicitAny". This setting causes the TypeScript compiler to enforce type declarations for all variables. Errors will be thrown if the compile encounters any variables whose types are implicitly set to "any". The only exception to "noImplicitAny" is if the compiler can deduce a variable's type based on previous statements, although even in then it is good practice to explicitly state types. 

Compiling the entire WVC project can be accomplished using the command: 

    tsc

Note that using the command "tsc" to compile all of the project's TypeScript source files only works because there is a tsconfig.json file in the base directory. 

A specific file can be compiled alone using the command:

    tsc {filename}

Please see the [Compilation] https://github.com/ValueChart/WebValueCharts/wiki/Compilation) page for information specifically about compiling WVC.

Please see the official TypeScript [website] (http://www.typescriptlang.org/) for more information about the language and compiler.


### Version Control Systems:

#### Git

TODO


### Dependency Managers:


#### Bower

Bower makes installing, tracking, and updating large numbers of dependencies easy. It primarily used to manage dependencies for one-page web applications that are being developed using frameworks, libraries, plugins, and other open source resources. Note that we are not using Bower to manage our Angular 2.0 dependencies because (owing to Angular 2.0's beta status) there is no official Angular 2.0 Bower package. Dependencies managed by bower are installed in the bower_components/ directory by default, but this overridden in our project (by the .bowerrc file) so that they are stored in app/vendors.

Common bower commands: 
- bower install (dependency package name) --save (save as standard dependency) or --save-dev (save as dev dependency)
- bower update 

More information about bower can be found here: [Bower](http://bower.io/)


#### npm

npm is very similar to Bower, but is more powerful and larger. npm is a utility that comes with NodeJS, and is Node's package manager. We are using npm to manage our development dependencies (like our lightweight development server, lite-server), and the TypeScript compiler (tsc). We are also using npm to manage dependencies like Angular 2.0, which are both development and production dependencies. npm will also be used to manage our server dependencies in the form of node modules if we decide to use NodeJS for our back-end. Dependencies managed by npm are stored in the node_modules/ folder.

Common npm commands: 
- npm install (dependency package name) --save (save as standard dependency) or --save-dev (save as dev dependency) or -g (install globally, usually in your user directory somewhere)
- npm update 
- npm start (refer to building and running the project)

More information about npm can be found here: [npm](https://www.npmjs.com/)


#### Typings

Typings is simple tool for managing TypeScript typing files. Typings makes retrieving typing files for libraries and packages easy, and it keeps a record of the typing files that the project depends on in its configuration file, typings.json. Files retrieved by Typings are stored in the typings/ directory. Typing files are retrieved by Typings from certain repositories, such as DefinitelyTyped. When installing typings using Typings, you must specify the source that the file is found in before the filename as: source~filename. Most typings files must be retrieved by Typings as global files, via the option --global. Note that in old versions of Typings global was referred to as ambient, and much of the usage online still uses this syntax.

Common Typings Commands:

To install a new typing file: typings install {source}~{filename} --save --global

to search for a typing file in all sources: typings search {searchTerm}

More information about Typings can be found here: [Typings](https://github.com/typings/typings)

### Build and Workflow Tools

#### Lite-Server

Lite-Server is a NodeJS development server that wraps around BrowserSync. BrowserSync is another development server that allows for live-reloading of modified files, among other things. However, it does not work well with one-page applications where routing is handled on the client side since it always queries the server when the URL changes and does not return index.html by default. Lite-Server keeps the great features of Browser-sync and adds support for single-page applications by configuring BrowserSync and adding a wrapper around it. The bs-config.js file contains configuration information for lite-server (mostly to allow it to find app/index.html as it searches for the index file in the project base file by default).

Lite-Server has been configured to run with the command npm start in the package.json file, but it can also be run with the command lite. Note that for this to work you have to install lite-server globally so that it is in your path, while you don't have to do this for npm start which will automatically look in the node_modules directory for an executable. Since Lite-Server is a NodeJS server, you must have the NodeJS runtime installed on your machine for it to work.

More information about lite-server: [Lite-Server](https://github.com/johnpapa/lite-server)


### Testing Frameworks:

WVC uses **Mocha**, **Chai**, and **supertest** for testing. Please see the dedicated [Testing] (https://github.com/ValueChart/WebValueCharts/wiki/Testing) for information about these tools.

### Production Tools:

WVC uses **NGINX** for a reverse proxy server, and **Pm2** to Daemonize and manage NodeJS processes. Please see the dedicated [Production Configuration] (https://github.com/ValueChart/WebValueCharts/wiki/The-Production-Server#production-configuration) section of the Production Server page for information about these tools.

