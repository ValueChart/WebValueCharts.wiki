# A Short Guide to Building and Running the Project.

Before anything else, make sure that you have the NodeJS runtime installed. If not, grab it here: [NodeJs](https://nodejs.org/en/)

You will also require bower, which can be installed via npm:

npm install bower -g



### Initial Project Setup:

First, make sure that you are in the base directory of the project. Then:

npm install 

(This should install the required typing files as well (via Typings), but double check to make sure that it has.)

bower install

### Building the Project

First, make sure that you are in the base directory of the project. Then:

tsc

(This will compile the whole the project. Make sure to double check that there are no compilation errors before proceeding. Note that the TypeScript compiler will still attempt to compile all files despite any errors. This means the project may work correctly despite build errors, but they should not be ignored.)

### Running the Project:

First make sure that you are in the base directory of the project, **and** that you have built the project. Then:

npm start

(This will start up the lite-server **and** compile the TypeScript files. The lite-server will fail to start if there are any compilation errors. Additionally, this will start a watch on all typescript files that triggers recompilation if any changes are found. This lets you edit typescript files without having to manually recompile and restart the server.)

**Important**: Compilation warnings and errors will not be displayed once lite-server is running. You should always compile using 'tsc' before committing to insure that there are no errors or warnings.

