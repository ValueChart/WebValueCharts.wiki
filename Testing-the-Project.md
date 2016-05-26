## Overview of Testing Structure

#### Why so many external tools?

JavaScript and TypeScript are difficult languages to test because they are executed by browsers (and compiled before execution in the case of TypeScript). The task of testing JavaScript and TypeScript is further complicated by the fact that most JavaScript frameworks and the TypeScript language itself make use of features that are in ECMA 6 (the most recent standard for JavaScript), but have not yet been adopted by browsers. The result is a complicated patchwork of external tools needed for testing to work properly. However, testing is worth the time required to configure external tools, and is easy to do once they are setup. 

#### Writing Tests: 

The project tests are written TypeScript. We have to write our tests in TypeScript because our code is written in TypeScript, and testing the JavaScript compiled from this code would be a nasty and unintuitive task. It would also do little to give us confidence in our TypeScript code.
Our tests use two libraries: Mocha, a testing framework, and Chai, an assertion library. This may be expanded later to include a mocking/spying library called Sinon. Mocha and Chai integrate very well together, have the same syntax, and in our case, follow the same Behavior Driven Development style. While two separate libraries may seem like needless complexity, Mocha and Chai are simply better than the other available options (Jasmine, QUnit), and their similarities lead to little additional complexity. The same goes for Sinon. It integrates into Mocha seamlessly, and is for the most part better than the other available options. See [Project Tools](https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools) for more information about Mocha, Chai, and Sinon. 
You can manually compile the project tests in JavaScript using tsc, but the testing workflow does this as part of running the tests.

## Running the Tests and the Testing Workflow:

#### Running Tests:

Before you run the tests, you should install Karma's command line interface using:

npm install -g karma-cli

This will globally install the package, meaning it should be placed in your Path.

Running the project's tests is a two step process: 

(From the project base directory)

1. karma start&
 - starts a local server and automatically open a chrome window. 
 - compiles the test code into JavaScript, and starts a watch on the test code which will automatically recompile it when changes are detected. The recompiled code is also automatically injected into the server, meaning it does not have to be restarted every time a change is made.
 - Should be run in the background (the &), as it will start a server.
2. karma run
 - Executes the tests in the chrome window, and displays their results in the terminal.
 - Can be done only when karma start has already been done, and the karma test server is running.
 - Will run all tests specified in the karma.conf.js file. This is all ts files in the test directory, and its child directories. 

#### Testing Workflow

What karma start does:

1. TypeScript test files are compiled into JavaScript by TS-Loader, a plugin for WebPack. 
2. TS-Loader/WebPack starts watching the TypeScript files for changes, so that they can be recompiled, and injected into the server when changes occur.
3. JavaScript files are converted from separate modules into static resources by WebPack.
4. Karma dependency injects the testing framework, Mocha, and the assertion library, Chai. This is why these libraries are not included in our test files.
5. Karma starts up a server and loads the test files and libraries.

What karma run does:

1. Executes tests and displays results in the terminal.
