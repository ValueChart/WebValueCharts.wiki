## List of Tools Used by Web ValueCharts (WVC)

### Languages:

#### TypeScript

TypeScript is an objected-oriented, strongly typed superset of JavaScript that is transpiled into JavaScript. TypeScript is actively developed by Microsoft, and is intended to solve many of the development and project management issues created by JavaScripts flaws. TypeScript does not replace JavaScript; it cannot be run by browser's JavaScript engines, which means it must always be compiled to JavaScript before execution. This relationship between TypeScript and JavaScript resembles that between Java and Java bytecode, where JavaScript acts as the instruction set for web browsers just as bytecode does for the Java Virtual Machine. So, instead of replacing JavaScript entirely, TypeScript becomes a higher level language **written** by developers to improve productivity. TypeScript's object-oriented paradigm, strong typing, and compile time error-checking are all intended to enhance productivity and aid refactoring.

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

Git is the version control system used by WVC. Git follows the distributed model, meaning that every developer working on a project has their own working repository that is a copy of the central repository. WVC' central repository is stored on Github at [github.com/ValueChart/WebValueCharts] (https://github.com/ValueChart/WebValueCharts).

An excellent set of tutorials for learning to use Git can be found at this [Atlassian page] (https://github.com/ValueChart/WebValueCharts).

Git is complicated version control system and can be used in many ways. WVC uses a simple workflow for Git that can be outline in the following rules:

1. Working commits should always be pushed to the main branch.
2. Broken commits that require attention from other developers should be pushed to a **temporary** branch.
3. Temporary branches should be deleted when they are no longer needed.
4. Commits should small, and relate to a single topic.
5. Merge commits should be avoided. Always use the rebase algorithm for pulling changes to avoid unnecessary merge commits.


Useful Git Commands:

To create a local clone of the central repository:

    git clone https://github.com/ValueChart/WebValueCharts.git

To retrieve commits from the central repository using the rebase algorithm:

    git pull --rebase

To stage a file for committing:

    git add {file_name}

where {file_name} is the name of the file to be staged.

To stage all changes for tracked and untracked files at once:

    git add -A

to stage all changes for tracked files at once:

    git add --update

See the [Git Homepage] (https://github.com/) for more information.


### Dependency Managers:

#### NPM

**NPM** is the package manager for NodeJS, and is bundled with most distributions (Ubuntu being the marked exception). WVC uses **NPM** to manage its server-side dependencies, which are mainly composed of ExpressJS its various middleware packages. **NPM** is also used for the project dependency on Angular 2, and for NodeJS based development tools like **lite-server** (see below). **NPM** uses the "package.json" file as a manifest for tracking packages in use by the project. Dependencies in this file are explicitly listed in two categories: regular dependencies, and development dependencies. Regular dependencies are dependencies that are required for the application to run in production, while development dependencies are only needed for development instances of WVC. 

Useful NPM commands:
 
To install all dependencies listed in the "package.json" file:

    npm install

To install a specific package:

    npm install {package_name} --save (save as regular dependency) or --save-dev (save as dev dependency) or -g (install globally)

where {package_name} is the name of the package to be installed. Globally installed packages will not be registered in WVC' "package.json" file. Instead, they will be installed in a global directory and added to the PATH variable. Utilities like the TypeScript compiler or Bower that must be used from the command line are usually installed globally.

To update all packages listed in the "Package.json" file:

    npm update 

To start the application by running the nodeJS server defined in WebValueCharts.js:

    npm start (refer to building and running the project)

See [Hosting the Client and Server] https://github.com/ValueChart/WebValueCharts/wiki/Locally-Hosting-the-Application#hosting-the-client-and-the-server for more information about this command.


More information about **NPM** can be found here: [npm](https://www.npmjs.com/)


#### Bower

**Bower** makes installing, tracking, and updating large numbers of JavaScript dependencies easy, and specifically intended to aid in developing one-page applications. WVC uses **Bower** to manage its client dependencies. **Bower** is not used to manage WVC' Angular 2.0 dependency because (owing to Angular 2.0's beta status) there is no official Angular 2 **Bower** package. Dependencies managed by **Bower** are installed in the "bower_components/" directory by default, but this overridden in WVC by the ".bowerrc" file so that they are stored in "app/vendors". Bower uses the "bower.json" file as a manifest to track **Bower** packages used by the project. 

Useful Bower commands: 

To install all packages registered in the "bower.json" file:

    bower install

To install a specific package:

    bower install {package_name} --save (save as standard dependency) or --save-dev (save as dev dependency)

To update all installed packages:

    bower update 

More information about bower can be found here: [Bower](http://bower.io/)

#### Typings

**Typings** is a tool for locating, retrieving, and managing TypeScript typings files to JavaScript packages. Please see the [Typings] (https://github.com/ValueChart/WebValueCharts/wiki/Compilation#typings-files) section of the Compilation page for information about TypeScript typings files and the **Typings** tool. It uses the manifest file "typings.json" to track typings files installed by a project. 

Useful Typings Commands:

To install all typings registered in "typings.json":

    typings install

To search for typings files for a JavaScript package:

    typings search {package_name}

where {package_name} is the name of JavaScript package. 

A typings file can be installed using the command:

    typings install {repository_name}~{typings_name} --save --global  

where {repository_name} is the name of repository the typings file is stored in, and {typings_name} is the name of the typings file.

More information about Typings can be found here: [Typings](https://github.com/typings/typings)

### Build and Workflow Tools

#### Lite-Server

**Lite-Server** is a NodeJS development server based on BrowserSync. BrowserSync is a development server that allows for live-reloading of modified files, and has support for complex testing workflows. BrowserSync does not work well with applications that use client-side routing because it always queries the server in response to URL changes and is not configured to return the index.html file by default. Lite-Server wrapps-around Browsync to add support for client-side routing. The bs-config.js file contains WVC' configuration for lite-server.

WVC uses **Lite-server** for hosting the application's client-side during development. Please see the [Locally Hosting the Application] (https://github.com/ValueChart/WebValueCharts/wiki/Locally-Hosting-the-Application#hosting-the-client) page for more information.

More information about lite-server can be found at the official [Github page](https://github.com/johnpapa/lite-server).


### Testing Frameworks:

WVC uses **Mocha**, **Chai**, and **supertest** for testing. Please see the dedicated [Testing] (https://github.com/ValueChart/WebValueCharts/wiki/Testing) for information about these tools.

### Production Tools:

WVC uses **NGINX** for a reverse proxy server, and **Pm2** to Daemonize and manage NodeJS processes. Please see the dedicated [Production Configuration] (https://github.com/ValueChart/WebValueCharts/wiki/The-Production-Server#production-configuration) section of the Production Server page for information about these tools.

