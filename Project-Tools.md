# Tools Used By the Project

### Version Control Systems:

#### Git:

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

#### The TypeScript Compiler (aka tsc)

The TypeScript compiler is what compiles TypeScript files into JavaScript files that browsers can execute. The compiler is configured by the tsconfig.json file in the main directory of the project. There are several important settings in the file, including "noImplicitAny". This setting is currently set to true in our configuration file, meaning that the TypeScript compiler will throw errors when it encounters typeless variables. This is a controversial setting in the community, but it does enforce better coding standards. The TypeScript compiler also produces .js.map files. These files hold information about JavaScript files that can be used to un-minify and un-build them. We are not committing either the .js.map files, nor the .js files that are produced by the compiler to this repository. This is in alignment with the rule that build artifacts should not be versioned.

To run the TypeScript compiler over the whole project: (From the main directory) tsc

To compile a specific file: tsc {filename}

Note that using the simple command "tsc" to compile the whole project only works because we have a tsconfig.json file in the base directory. 

More information about the TypeScript Compiler: [tsc](https://www.typescriptlang.org/docs/handbook/compiler-options.html)


### Testing Tools

#### Karma

Karma is a test launcher that allows our test suite to be executed in deployment environments (such as Chrome), and provides features like live-reloading of changed code (similar to BrowserSync), and automatic execution of tests. Karma is a platform for testing, not a testing framework in of itself, and it is compatible with many popular testing frameworks. Since Karma is developed by the Angular team, it has excellent integration with Angular 2.0, which is one of the reasons we are using it. The other is that it massively simplifies web testing (once the configuration is over with). The karma.conf.js file in the base directory configures Karma. It is useful to note here that Karma is composed of a central dependency and many smaller plugins. We have karma, karma-mocha, karma-chai, karma-chrome-launcher, karma-typescript-preprocessor-2 and karma-webpack as plugins so that we may use these frameworks/libraries along with Karma. These plugins require that the project be co-dependent on their full versions as well, which is why package.json also lists Mocha, Chai, and WebPack as dev-dependencies. To use Karma with browsers, including the headless browser PhantomJS, additional plugins must be installed and then configured in karma.conf.js. We currently have karma-chrome-launcher as a dev-dependency so that Karma can launch the tests in Chrome.

Please refer to [Testing the Project](https://github.com/ValueChart/WebValueCharts/wiki/Testing-the-Project) for information about how to run Karma and execute the project's tests.

More information about Karma: [Karma](https://karma-runner.github.io/0.13/index.html)

#### WebPack

WebPack is a module bundler that we use to combine our TypeScript modules into a single static asset that we can test. TypeScript makes uses of CommonJS style modules. Modules are created using "export" statements and imported using "import" statements. Since modules are a part of the ECMA 6 standard that has not yet been completely implemented by the major browsers, import and export statements are not something that can be understood by browsers. WebPack allows us to remove these statements and combine our TypeScript assets together for testing without losing the organization that modules bring. Note that this is not necessary in our application code because we are using SystemJS to load modules dynamically in the browser. The file webpack.config.js configures WebPack in our application.

More information about WebPack: [WebPack](https://webpack.github.io/)

### Testing Frameworks:

#### Mocha

Mocha is a JavaScript test framework that can be used in the browser, or in the NodeJS runtime. Mocha integrates well with Karma, but lacks assertion and spy/mock libraries. Chai is the assertion library that we are using along with Mocha as they have essentially the same syntax and appearance. We are not currently using any libraries for spying and mocking, but may use Sinon in the future if we require this functionality. Mocha is great partially because it facilitates a behavior driven development testing style, where the syntax of tests is declarative and can be read almost as a sentence describing what we are testing. This allows tests to be understandable to non-developers and developers alike, and allows tests to also serve as a specification of behavior. 

More information about Mocha: [Mocha](http://mochajs.org/)

#### Chai

Chai is a JavaScript assertion library for testing. It provides syntactic sugar for both test driven development and behavior driven development. We are currently using it in the style of behavior driven development under the assumption that this is more understandable to non-developers. However, test driven development and behavior driven development are almost the same thing; the main difference is in syntax and in the degree of syntactic sugar. We are writing tests as specifications of behavior, and as a way of ensuring correctness. We should try to write tests for features before, or during the implementation of that feature.

More information about Chai: [Chai](http://chaijs.com/)

