# Tools Used By the Project

### Dependency Managers:

#### Bower

Bower makes installing, tracking, and updating large numbers of dependencies easy. It primarily used to manage dependencies for one-page web applications that are being developed using frameworks, libraries, plugins, and other open source resources. Note that we are not using Bower to manage our Angular 2.0 dependencies because (owing to Angular 2.0's beta status) there is no official Angular 2.0 Bower package. Dependencies managed by bower are installed in the bower_components/ directory by default, but this override in our project (by the .bowerrc file) so that they are stored in app/vendors.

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

Typings is simple tool for managing TypeScript typing files. Typings makes retrieving typings files for libraries and packages easy, and it keeps a record of the typing files that the project depends on in its configuration file, typings.json. Files retrieved by Typings are stored in the typings/ directory.

Refer to link below for an overview of typings commands.

More information about Typings can be found here: [Typings](https://github.com/typings/typings)

### Build and Workflow Tools

#### Lite-Server

Lite-Server NodeJS development server that wraps around BrowserSync. It has some excellent features like live reloading of modified files, and support for single-page applications. The bs-config.js file contains configuration information for lite-server (mostly to allow it to find app/index.html).

Lite-Server has been configured to run with the command npm start in the package.json file, but it can also be run with the command lite-server.

More information about lite-server: [Lite-Server](https://github.com/johnpapa/lite-server)

#### The TypeScript Compiler (aka tsc)

The TypeScript compiler is what compiles TypeScript files into JavaScript files that browsers can execute. The compiler is configured by the tsconfig.json file in the main directory of the project. There are several important settings in the file, including "noImplicitAny". This setting is currently set to true in our configuration file, meaning that the TypeScript compiler will throw errors when it encounters typeless variables. This is a controversial setting in the community, but it does enforce better coding standards. The TypeScript compiler also produces .js.map files. These files hold information about JavaScript files that can be used to un-minify and un-build them.

To run the TypeScript compiler over the whole project: (From the main directory) tsc

More information about the TypeScript Compiler: [tsc](https://www.typescriptlang.org/docs/handbook/compiler-options.html)


### Testing Tools

#### Karma

Karma is a test launcher that allows our test suite to be executed in deployment environments (such as Chrome), and provides features like live-reloading of changed code, and automatic execution of tests. Karma is a platform for testing, not a testing framework in of itself, and it is compatible with many popular testing frameworks. Since Karma is developed by the Angular team, it has excellent integration with Angular 2.0, which is one of the reasons we are using it. The other is that it massively simplifies web testing (once the configuration is over with). The karma.conf.js file in the base directory configures Karma. It is useful to note here that Karma is composed of a central dependency and many smaller plugins. We have karma, karma-mocha, karma-chai, karma-chrome-launcher, karma-typescript-preprocessor-2 and karma-webpack as plugins so that we may use these frameworks/libraries along with Karma. These plugins require that the project be co-dependent on their full versions as well, which is why package.json also lists Mocha, Chai, and WebPack as dev-dependencies.

Please refer to [Testing the Project for information about how to run Karma](https://github.com/ValueChart/WebValueCharts/wiki/Testing-the-Project)

More information about Karma: [Karma](https://karma-runner.github.io/0.13/index.html)

#### Mocha
