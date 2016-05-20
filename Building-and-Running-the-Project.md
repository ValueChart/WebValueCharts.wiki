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

First make sure that you are in the base directory of the project. Then:

npm start

(This will start up the lite-server **and** compile the TypeScript files. The lite-server will fail to start if there are any compilation errors. Additionally, this will start a watch on all typescript files that triggers recompilation if any changes are found. This lets you edit typescript files without having to manually recompile and restart the server.)

Note that at the moment there is an issue where you have to manually change your URL to {{baseURL}}/app/index.html to access the application. Additionally, live-reload may force to do this whenever you make changes to files. Currently trying to fix this.