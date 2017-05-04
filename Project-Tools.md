## List of Tools Used by Web ValueCharts (WVC)

### Languages:

#### TypeScript

TypeScript is an objected-oriented, strongly typed superset of JavaScript that is transpiled into JavaScript. TypeScript is actively developed by Microsoft, and is intended to solve many of the development and project management issues created by JavaScripts flaws. TypeScript does not replace JavaScript; it cannot be run by browser's JavaScript engines, which means it must always be compiled to JavaScript before execution. This relationship between TypeScript and JavaScript resembles that between Java and Java bytecode, where JavaScript acts as the instruction set for web browsers just as bytecode does for the Java Virtual Machine. So, instead of replacing JavaScript entirely, TypeScript becomes a higher level language **written** by developers to improve productivity. TypeScript's object-oriented paradigm, strong typing, and compile time error-checking are all intended to enhance productivity and aid refactoring.

The TypeScript compiler is what compiles TypeScript into JavaScript files that browsers can execute. TypeScript files compiled one-to-one into JavaScript files with no minification by default. Compiled files are in "strict" JavaScript (see [Strict Mode] (https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Strict_mode)) and are optimized for speed. Comments from the TypeScript source files can be retained in the compiled files if desired. The TypeScript compiler also produces .js.map files. .js.map files specify mappings between JavaScript files and their TypeScript sources and are used by browsers to display a project's source files instead of its compiled files the developer tools resource list. The WVC' repository does not contain any compiled files (.js or .js.map) and no compiled files should ever be committed. Build artifacts do not belong in a repository.


The TypeScript compiler is configured by the tsconfig.json file in the main directory of the project. There are several important settings in the file, including "noImplicitAny". This setting causes the TypeScript compiler to enforce type declarations for all variables. Errors will be thrown if the compile encounters any variables whose types are implicitly set to "any". The only exception to "noImplicitAny" is if the compiler can deduce a variable's type based on previous statements, although even in then it is good practice to explicitly state types. 

Compiling the entire WVC project can be accomplished using the command: 

    tsc

or, if the **gulp** command line tools have been installed, with

    gulp compile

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

### Build and Workflow Tools

#### Gulp

Gulp is a build tool written in NodeJS and based on streams. It is used by WVC to automate key project tasks including:

- project compilation
- testing
  - client unit tests
  - client end-to-end tests
  - server tests
- starting local servers/hosting the project.

The file 'gulpfile.js' in the project's main directory implements gulp "tasks", which are the abstraction used by gulp. You must install the gulp command line tools to execute these tasks manually. To do this:

    npm install gulp-cli -g

Do 'gulp {task name}' to execute a gulp task. WVC has a number of tasks. The are summarized as follows:

    gulp compile:tests        - compile the project's TypeScript tests into JavaScript.
    gulp compile:source       - compile the project's TypeScript source code into JavaScript.
    gulp compile              - Compile the entire project into JavaScript.
    gulp start                - Start a local server with incremental compilation and change injection.
    gulp                      - ^^ as above
    gulp test:unit            - Run the project's client-side unit tests (compiles all code).
    gulp unit                 - Run the project's client-side unit tests (only compiles tests).
    gulp test:e2e             - Run the project's client-side end-to-end tests (compiles all code; starts a server).
    gulp e2e                  - Run the project's client-side end-to-end tests (only compiles tests; expects a local server to be running).
    gulp test:server          - Run the project's server-side tests (compiles all code; starts a server).
    gulp server               - Run the project's server-side tests (only compiles tests; expects a local server to be running).
    gulp test                 - Run all of the project tests (compiles all code; starts a server).

See gulp's [homepage](http://gulpjs.com/) for more information.

#### Karma

Karma is a test launcher that executes unit tests in a browser. Karma is a platform for testing, not a testing framework in of itself, and it is compatible with many popular testing frameworks. Since Karma is developed by an offshoot of the Angular team, it integrates (using some shims) with Angular 2.0. 

The "karma.conf.js" file in the base directory configures Karma. 

The "karma-test-shim.js" file in the base directory is a shim that allows Karma to use SystemJS to load dependencies and test files while executing tests in the browser.

The "systemjs-angular-loader.js" file in the base directory is another shim that enables SystemJS to work with Karma.

It is useful to note here that Karma is composed of a central package and many smaller plugins. WVC uses karma, karma-mocha, karma-chai, karma-chrome-launcher, and karma-htmlfile-reporter as plugins so that we may use these frameworks/libraries along with Karma. These plugins require that the project be co-dependent on their full versions as well, which is why the package.json manifest also lists Mocha, and Chai as development dependencies. To use Karma with additional browsers, including the headless browser PhantomJS, additional plugins must be installed and then configured in karma.conf.js.

See Karma's [homepage](https://karma-runner.github.io/1.0/index.html) for more information.

### Testing Frameworks:

WVC uses **Mocha**, **Chai**, and **supertest** for unit testing. It uses Protractor for end-to-end testing. Please see the dedicated [Testing] (https://github.com/ValueChart/WebValueCharts/wiki/Testing) for information about these tools.

### Production Tools:

WVC uses **NGINX** for a reverse proxy server, and **Pm2** to Daemonize and manage NodeJS processes. Please see the dedicated [Production Configuration] (https://github.com/ValueChart/WebValueCharts/wiki/The-Production-Server#production-configuration) section of the Production Server page for information about these tools.

