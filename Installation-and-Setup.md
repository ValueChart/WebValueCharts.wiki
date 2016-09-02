Setting up the Web ValueCharts (WVC) project for development is a two stage process. First, the source code must be retrieved from the repository where it is stored by cloning it using **Git**. Second, the project's dependencies must be obtained. This second step is required because the source code does not contain the project's dependencies; instead it contains two manifests that list these dependencies. This reduces the size of the central repository, keeps the project code cleaner, and allows for more effective change tracking since dependencies are often large and confusing to interpret in the commit log. Under no circumstance should any dependencies be committed to the WVC repository. Keeping track of dependencies using manifest files is possible because of the excellent dependency management tools available for web development like **NPM** and **Bower**, which are discussed below.


## Cloning the Repository

The WVC repository must be cloned to obtain the project's source code. Because the project's central repository is on GitHub, WVC uses the **Git** version control system (VCS) by necessity. Git is a free, command line VCS that uses the distributed repository model. GUI applications for Git exist, but they will not be addressed in this development guide. Git's usage of a distributed model means that every individual working on a project using Git must have their own working copy of the central repository. Obtaining a working copy of the central repository (often referred to as the origin) is done by cloning. Cloning locally duplicates an existing repository, complete with its entire commit history and contents. Changes that individuals make to the project in the course of development can be "committed" to the cloned repository in order to create a snapshot of current source code. However, these changes will not be available to other developers because they do not affect the central repository. Local commits can be "pushed" to the central repository in order to make them available to all other developers. A local repository must have the same commit history as the origin in order to push commits. If an origin has commits the local repository is lacking, they can be obtained by "pulling" from the central repository.

Please see this [page] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#git) for more information about Git.

### Getting Git

Git must be installed before it can be used. It is available for download [here](https://git-scm.com/downloads). Note that Git must be placed in your PATH variable in order for its commands to work. 

### Commands for Cloning

The WVC repository can be cloned once Git is installed using the following commands:

    cd {parent_directory}
    git clone https://github.com/ValueChart/WebValueCharts.git

where {parent_directory} is the system path the directory that is to be the parent of the local repository.

Executing these commands will cause Git to automatically create a new directory called WebValueCharts to hold the local repository, and then copy all of WVC's source files into this directory. The WebValueCharts directory name can be changed once cloning is complete to no effect. 

## Installing Dependencies

As noted above, the Github WVC repository does not contain any of the project's dependencies. Instead, it has the package.json and bower.json manifest files. The package.json file tracks **NPM** dependencies managed by NPM, while the bower.json file tracks dependencies managed by Bower.


### NPM

**NPM** is the dependency manager used by WVC for development dependencies, server/back-end dependencies, and the Angular 2 framework. NPM is the package manager for NodeJS and comes bundled with most NodeJS installs. NPM managed dependencies are place in the "node_modules" directory by default. WVC uses preserves this because it is a recognized standard for web development that could be confusing if changed. 

Please see this [page](https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#npm) for more information about NPM


#### Getting NPM

NPM is installed automatically along with most distributions of NodeJS (Ubuntu being the marked exception). NodeJS is required to host WebValueCharts in both development and production locations (see [Locally Hosting the Application] (https://github.com/ValueChart/WebValueCharts/wiki/Locally-Hosting-the-Application#hosting-the-client-and-the-server)) meaning this is not an issue. NodeJS is available for download [here] (https://nodejs.org/en/). The installation should automatically place NPM and NodeJS in the PATH variable. 

Aside for MacOS users: NPM can have permissions issues when running on MacOS machines. An excellent guide to fixing these issues is provided by NPM [here] (https://docs.npmjs.com/getting-started/fixing-npm-permissions). 

#### Installing NPM Dependencies

Dependencies managed by NPM can be downloaded once NodeJS is installed using the following commands:

    npm install typings -g
    npm install

This will automatically create the "node_modules" directory under the project's root directory if it does not exist.

The "npm install typings -g" command only has to be executed during first-time setup. Running after this will simply re-install the typings package. It must be executed before "npm install" because the WVC package.json file is configured to run the command "typings install" after "npm install" finishes. The typings tool is outside of the scope of installation and setup. More information about it can be found in [Project Tools] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#typings) and [Compilation] (https://github.com/ValueChart/WebValueCharts/wiki/Compilation#typings).

### Bower

**Bower** is a dependency manager specifically intended for building web clients. WVC uses Bower to manager client side dependencies only. Bower installs dependencies to the "bower_components" directory by default, but this is overridden by the .bowerrc config file to use the "client/vendors" directory instead. Unfortunately, the Angular 2 framework, although a client dependency, is currently not available via Bower because it is still in development. It is the only client dependency managed by NPM.

Please see this [page] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#bower) for more information about Bower.

#### Getting Bower

Bower can be installed as a global package using NPM. This is done with the command:

    npm install bower -g

NPM should automatically place bower in the PATH variable when it is installed globally.

#### Installing Bower Dependencies

Bower dependencies can be installed using the command:

    bower install
