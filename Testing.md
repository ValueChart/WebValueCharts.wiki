JavaScript and TypeScript are difficult languages to test because they are usually executed by browsers and, in the case of TypeScript, need to be compiled before execution. The task of testing JavaScript and TypeScript is further complicated by the fact that most JavaScript frameworks and TypeScript make use of features that are in ES6, but have not yet been adopted by browsers. A simple solution is to execute tests in the NodeJS environment using a NodeJS compatible testing framework. Web ValueCharts (WVC) uses **Mocha** for this purpose. The drawback of using NodeJS is that standard Web APIs are not available for use in any tests.

## Running the Test Suite

The existing test suite can be divided into two groups: model class tests, and server endpoint tests. Model class tests test the classes used as the basic ValueCharts data structures by WVC. It is of paramount importance that these classes are functioning as intended because they fulfill a central role in the correct operation of the application. All model classes currently have thorough tests, which should be continued throughout the project's life. Similarly, server endpoints fulfill a key role in WVC, and the server endpoint tests insure that they are working properly. They are also hard to test for proper operation through simple usage, which is fixed by writing explicit and thorough tests. 

The WVC server must be started locally prior to running the test suite for the server endpoint tests to work. The local host cannot be the client only server; it must be ValueCharts custom server. It is not absolutely necessary to start the local server, but every endpoint test will without it running. The server can be started using the command:

    npm start

Then, the test suite can be run with mocha using the following command:

    npm test

This will first compile WVC source and test files, and then execute the tests. The test results are displayed in the terminal window where they are executed.


## Writing Tests

WVC's tests are written TypeScript. The test absolute must be written in TypeScript because the source code is written in TypeScript, and testing the JavaScript compiled from this code would be a nasty and unintuitive task. It would also do little to give us confidence in our TypeScript code. Our tests use two libraries: Mocha, a testing framework, and Chai, an assertion library. This may be expanded later to include a mocking/spying library called Sinon. Mocha and Chai integrate very well together, have the same syntax, and in our case, follow the same Behavior Driven Development style. While two separate libraries may seem like needless complexity, Mocha and Chai are simply better than the other available options (Jasmine, QUnit), and their similarities lead to little additional complexity. The same goes for Sinon. It integrates into Mocha seamlessly, and is for the most part better than the other available options. See Project Tools for more information about Mocha, Chai, and Sinon. You can manually compile the project tests in JavaScript using tsc, but the testing workflow does this as part of running the tests.


### Using BDD Style

### Testing config File

### 

### Writing End-to-End Tests


