JavaScript and TypeScript are difficult languages to test because they are usually executed by browsers and, in the case of TypeScript, need to be compiled before execution. The task of testing JavaScript and TypeScript is further complicated by the fact that most JavaScript frameworks and TypeScript make use of features that are in ES6, but have not yet been adopted by browsers. A simple solution is to execute tests in the NodeJS environment using a NodeJS compatible testing framework. Web ValueCharts (WVC) uses **Mocha** for this purpose. The drawback of using NodeJS is that standard Web APIs are not available for use in any tests.

## Running the Test Suite

The existing test suite can be divided into two groups: model class tests, and server endpoint tests. Model class tests test the classes used as the basic ValueCharts data structures by WVC. It is of paramount importance that these classes are functioning as intended because they fulfill a central role in the correct operation of the application. All model classes currently have thorough tests, which should be continued throughout the project's life. Similarly, server endpoints fulfill a key role in WVC, and the server endpoint tests insure that they are working properly. They are also hard to test for proper operation through simple usage, which is fixed by writing explicit and thorough tests. 

The WVC server must be started locally prior to running the test suite for the server endpoint tests to work. The local host cannot be the client only server; it must be ValueCharts custom server. It is not absolutely necessary to start the local server, but every endpoint test will without it running. The server can be started using the command:

    npm start

Then, the test suite can be run with **Mocha** using the following command:

    npm test

This will first compile WVC source and test files, and then execute the tests. The test results are displayed in the terminal window when testing is complete.

What "npm test" actually does is execute the following commands in order:

    tesc
    node test.js

where "test.js" is the config file is used to automatically discover and run all JavaScript files in the "test/" directory.


## Writing Tests

All of WVC's tests are written in TypeScript. The tests are written using two libraries: **Chai** and **supertest**. 

### Chai

**Chai** is an assertion library that integrates well with **Mocha**. **Chai** and **Mocha** have similar syntax, and can written with the same Behavior Driven Development (BDD) style. While the separation of testing framework and assertion libraries may seem like needless complexity, Mocha and Chai are simply better than options that combine them like Jasmine, and QUnit. 

Please see the [Chai Documentation] (http://chaijs.com/) for more information, and the "CategoricalDomain.test.ts" file for a well commented example of how to use **Chai** with **Mocha**.

### supertest

**supertest** is a high level library for testing NodeJS HTTP servers. The project uses it for testing the WVC server endpoints because it is simple, and because both the Angular 2 HTTP request methods and the standard Web API for making HTTP requests are unavailable when testing in the NodeJS environment. **supertest** also integrates fluently with **Chai's** assertions and with **Mocha's** promise system for asynchronous tests.

Please see the [supertest documentation] (https://github.com/visionmedia/supertest) for more information, and the Users.test.ts file for a commented example of how to use **supertest with **Chai** and **Mocha**

### Using BDD Style

WVC's tests are written in the Behavior Driven Development style. BDD prescribes that tests be written to test expected behavior only. This means that good BDD style tests are implementation independent. Implementation independence is important as it allows tests to be written once and work forever, unless the expected behaviour of code changes. However, if expected behavior changes, tests would need to be updated regardless of their style. Using BDD also means that the tests can be read and used as a description of how code should behave. This is extremely useful, especially when applied to complicated, high level classes.

Both **Mocha** and **Chai** support BDD style tests. **Mocha's** usage of specific blocks to describe, and give context to tests is very well suited to BDD because it allows for tests natively contain extensive explanations that are printed to the console during execution. **Chai** has a specific testing style referred to as ""expect/should"" that is specifically intended for writing BDD assertions. Note that WVC always uses expect rather should.  

Please see the [expect/should documentation] (http://chaijs.com/api/bdd/) for more information about using **Chai** in this style. 


### Writing End-to-End Tests

WVC currently has no end-to-end tests. End-to-end tests insure that a web application works as expected **in** the browser by simulating user inputs. Common user interactions with WVC like logging in, creating a ValueChart, joining a ValueChart, and deleting an existing ValueChart can be tested in this manner. Writing a large body of end-to-end tests that cover the most common and important usages of WVC would provide developers with the ability to regression test before committing and deploying new version of the application, reducing the accidental creation of bugs/breakin issues. Unfortunately, native Angular 2 support for end-to-end testing is forthcoming, but not yet released. An important future task for the WVC project will be to write a comprehensive end-to-end test suite when the Angular 2's native testing tools are completed.

