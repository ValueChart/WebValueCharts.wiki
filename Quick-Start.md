
Web ValueCharts (WVC) is a complex project that relies on many development tools. The various pages of Development Guide contain in-depth explanations of these tools and how they should be used. However, this guide is intended for developers contributing to WVC and contain a wealth of detail that is unnecessary for those that want to setup the project quickly, or for evaluative purposes. What follows is a condensed guide to retrieving, compiling, and running WVC. Note that the following guide requires moderate proficiency with the command line.



### Retrieving the Project

Open the **Bash** command line program. 

#### 1. Obtaining the Source Code

Obtain the WVC source code from the git repository using the following commands:

    cd {parent_directory}
    git clone https://github.com/ValueChart/WebValueCharts.git

where {parent_directory} is the system path the directory that is to be the parent of the local repository.


#### 2. Obtaining the Dependencies

NodeJS must be installed before steps 2, 3, and 4 can be completed. It can be obtained from the [NodeJS website] (https://nodejs.org/en/).

Once NodeJS is installed, the WVC dependencies can be obtained using the following commands:

    npm install typings -g
    npm install bower -g
    npm install
    bower install


### 3. Compiling

The TypeScript compiler must be installed before the project's source code can be installed using the following command:

    npm install typescript -g

Then use the following command to compile the project:

    tsc

Compiling should produce no errors.

### 4. Running Web ValueCharts

The local server can be started using:

    npm start

Open a browser and navigate to [localhost:3000/] (http://localhost:3000/) to use the locally hosted application. 
