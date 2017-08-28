
Web ValueCharts (WVC) is a complex project that relies on many development tools. The various pages of Development Guide contain in-depth explanations of these tools and how they should be used. However, this guide is intended for developers contributing to WVC and contains detail that is unnecessary for those that want to setup the project quickly for evaluative purposes. What follows is a condensed guide to retrieving, compiling, and running WVC. Note that the following guide requires moderate proficiency with the command line.


## Quick Start Instructions:

Open the **Bash** command line program. 

### 1. Obtaining the Source Code

Obtain the WVC source code from the git repository using the following commands:

    cd {parent_directory}
    git clone https://github.com/ValueChart/WebValueCharts.git

where {parent_directory} is the system path the directory that is to be the parent of the local repository.


### 2. Obtaining the Dependencies

NodeJS must be installed before steps 2, 3, and 4 can be completed. It can be obtained from the [NodeJS website](https://nodejs.org/en/).

Once NodeJS is installed, the WVC dependencies can be obtained using the following commands:

    npm install

### 3. Compiling and Running Web ValueCharts:

WVC uses a build system called Gulp to automate important development tasks. For simplicity, most important gulp tasks have easy-to-execute npm aliases. Compiling and hosting the project can be accomplished with the command:

    npm start

(This is the same command as ```gulp start```, which requires that the gulp command line utilities are installed)

Open a browser and navigate to [localhost:3000/](http://localhost:3000/) to view the locally hosted application. 
