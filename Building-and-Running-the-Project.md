# A Short Guide to Building and Running the Project.

Before anything else, make sure that you have the NodeJS runtime installed. If not, grab it here: [NodeJs](https://nodejs.org/en/)

You will also require bower, Typings, and Typescript compiler, which can be installed via npm:

npm install bower -g

npm install typings --global

npm install -g typescript

### Initial Project Setup:

First, make sure that you are in the base directory of the project. Then:

npm install 

This should install the required typing files as well (via Typings), but double check to make sure that it has. If it hasn't, use:

typings install

Finally:

bower install

**Note**: You may seen errors in the console when running npm install and bower install. Don't worry about these too much. The install almost always recovers from errors, especially unimportant ones like deprecated packages, etc.

### Building the Project

First, make sure that you are in the base directory of the project. Then:

tsc

This will compile the whole the project. Make sure to double check that there are no compilation errors before proceeding. Note that the TypeScript compiler will still attempt to compile all files despite any problems that it encounters. This means the project may work correctly in spite of type checking or declaration errors, but they should not be ignored. A lot of the value that TypeScript offers is in the static checking of code at compile time, and the errors this finds.

**Note**: You should build the project before running it to insure that there are no compile errors. However, you do not need to as npm start runs the tsc compile in watch mode at the same time as it starts the server. 

### Running the Project:

First make sure that you are in the base directory of the project. Then:

npm start

(This will start up the lite-server **and** compile the TypeScript files. The lite-server will fail to start if there are any compilation errors. Additionally, this will start a watch on all typescript files that triggers recompilation if any changes are found. This lets you edit typescript files without having to manually recompile and restart the server.)

**Important**: Compilation warnings and errors are only shown during the first compile, before the server is started. They will not be displayed once lite-server is running. You should always compile using "tsc" before committing to insure that there are no errors or warnings which were suppressed and went unnoticed.

