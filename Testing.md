JavaScript and TypeScript are difficult languages to test because they are usually executed by browsers and, in the case of TypeScript, need to be compiled before execution. The task of testing JavaScript and TypeScript is further complicated by the fact that most JavaScript frameworks and the TypeScript language make use of features that are in ES6, but have not yet been implemented by browsers. 

WVC has three different kinds of tests:
- client-side unit tests
- client-side end-to-end tests
- server-side unit tests 

The client-side unit test are executed in the browser by Karma and the client-side end-to-end tests are executed in the browser by Protractor. The server-side unit tests are NodeJS based and executed as a NodeJS script. This is necessary because cross-site request restrictions do not (easily) allow requests to be made across different domains - something that is necessary to run server-side tests in the browser.

All three sets of tests are implemented using the Mocha framework and Chai assertions.

## Running the Test Suite

The client-side unit test suite can be divided into two groups: model class tests, and utility tests. Model class tests test the classes used as the basic ValueCharts data structures by WVC. It is of paramount importance that these classes are functioning as intended because they fulfill a central role in the correct operation of the application. All model classes currently have thorough tests, which should be continued throughout the project's life. Similarly, utilities fulfill a key role in WVC, and must be checked for correctness.

The WVC server must be started locally prior to running the server-side unit tests or the client-side end-to-end tests. There are three ways to accomplish this:

### Method 1

1. Start the server manually:

       npm start            (or 'gulp start')

2. Run the tests individually (all three of the following commands will compile ONLY the test files):

       gulp unit            Executes client-side unit tests.   
       gulp e2e             Executes client-side end-to-end tests.
       gulp server          Executes server-side end-to-end tests.


### Method 2

1. Run the test suites individually.

       gulp test:unit      Executes client-side unit tests.
       gulp test:e2e       Executes client-side end-to-end tests.
       gulp test:server    Executes client-side unit tests. 

Each of these commands will compile the entire project and start a local server if necessary. It is important that a local server is NOT already running when executing these commands:

### Method 3

1. Execute all of WVC' tests at once.

       gulp test

This command will compile the entire project (tests + source code), start a local server, and then execute all three sets of tests.

#### Test Results

HTML test reports are placed in the "/test/reports" directory.

## Writing Tests

All of WVC's tests are written in TypeScript. The tests are written using three libraries: **Chai**, **Chai-as-promised**, **supertest**, and **Protractor**. 

**Chai** is used across all three sets of tests. **supertest** is exclusively used to for testing server endpoints. **Protractor** is exclusively used for end-to-end testing on the client-side. 

**Chai-as-promised** is a small extension of **Chai** that provides support for promises. It is used (mostly) for end-to-end testing along with **protractor**.


### Chai

**Chai** is an assertion library that integrates well with **Mocha**. **Chai** and **Mocha** have similar syntax, and can written with the same Behavior Driven Development (BDD) style. While the separation of testing framework and assertion libraries may seem like needless complexity, Mocha and Chai are simply better than options that combine them like Jasmine, and QUnit. 

Please see the [Chai Documentation] (http://chaijs.com/) for more information, and the "CategoricalDomain.test.ts" file for a well commented example of how to use **Chai** with **Mocha**.

### supertest

**supertest** is a high level library for testing NodeJS HTTP servers. The project uses it for testing the WVC server endpoints because it is simple, and because both the Angular 2 HTTP request methods and the standard Web API for making HTTP requests are unavailable when testing in the NodeJS environment. **supertest** also integrates fluently with **Chai's** assertions and with **Mocha's** promise system for asynchronous tests.

Please see the [supertest documentation] (https://github.com/visionmedia/supertest) for more information, and the Users.test.ts file for a commented example of how to use **supertest with **Chai** and **Mocha**

### Protractor

Forthcoming.

### Using BDD Style

WVC's tests are written in the Behavior Driven Development style. BDD prescribes that tests be written to test expected behavior only. This means that good BDD style tests are implementation independent. Implementation independence is important as it allows tests to be written once and work forever, unless the expected behaviour of code changes. However, if expected behavior changes, tests would need to be updated regardless of their style. Using BDD also means that the tests can be read and used as a description of how code should behave. This is extremely useful, especially when applied to complicated, high level classes.

Both **Mocha** and **Chai** support BDD style tests. **Mocha's** usage of specific blocks to describe, and give context to tests is very well suited to BDD because it allows for tests natively contain extensive explanations that are printed to the console during execution. **Chai** has a specific testing style referred to as ""expect/should"" that is specifically intended for writing BDD assertions. Note that WVC always uses expect rather should.  

Please see the [expect/should documentation] (http://chaijs.com/api/bdd/) for more information about using **Chai** in this style. 


