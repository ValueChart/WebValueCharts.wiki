Setting up the Web ValueCharts (WVC) project for development is a two stage process. First, the source code must be retrieved from the repository where it is stored by cloning it using **Git**. Second, the project's dependencies must be obtained. This second step is required because the source code does not contain the project's dependencies; instead it contains two manifests that list these dependencies. This reduces the size of the central repository, keeps the project code cleaner, and allows for more effective change tracking since dependencies are often large and confusing to interpret in the commit log. Under no circumstance should any dependencies be committed to the WVC repository. Keeping track of dependencies using manifest files is possible because of the excellent dependency management tools available for web development like **NPM** and **Bower**, which are discussed below.


## Cloning the Repository

### Git

The WVC repository must be cloned to obtain the project's source code. Because the project's central repository is on GitHub, WVC uses the **Git** version control system (VCS) by necessity. Git is a free, command line VCS that uses the distributed repository model. GUI applications for Git exist, but they will not be addressed in this development guide. Git's usage of a distributed model means that every individual working on a project using Git must have their own working copy of the central repository. Obtaining a working copy of the central repository (often referred to as the origin) is done by cloning. Cloning locally duplicates an existing repository, complete with its entire commit history and contents. Changes that individuals make to the project in the course of development can be "committed" to the cloned repository in order to create a snapshot of current source code. However, these changes will not be available to other developers because they do not affect the central repository. Local commits can be "pushed" to the central repository in order to make them available to all other developers. A local repository must have the same commit history as the origin in order to push commits. If an origin has commits the local repository is lacking, they can be obtained by "pulling" from the central repository.

Please see this [page] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#git) for more information about Git.

#### Getting Git

Git must be installed before it can be used. It is available for download [here](https://git-scm.com/downloads). Note that Git must be placed in your PATH variable in order for its commands to work. 

#### Cloning

The WVC repository can be cloned once Git is installed using the following commands:

    cd {parent_directory}
    git clone https://github.com/ValueChart/WebValueCharts.git

where {parent_directory} is the system path the directory that is to be the parent of the local repository.

Executing these commands will cause Git to automatically create a new directory called WebValueCharts to hold the local repository, and then copy all of WVC's source files into this directory. The WebValueCharts directory name can be changed once cloning is complete to no effect. 

## Installing Dependencies

As noted above, the Github WVC repository does not contain any of the project's dependencies. Instead, it has the package.json and bower.json manifest files. The package.json file tracks **NPM** dependencies managed by NPM, while the bower.json file tracks dependencies managed by Bower.


### NPM


#### Getting NPM


#### Installing NPM Dependencies

See this [page](https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#npm) for more information about NPM


### Bower

#### Getting Bower


#### Installing Bower Dependencies

See this [page](https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#bower) for more information about Bower

