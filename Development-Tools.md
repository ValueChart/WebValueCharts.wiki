
There are a great number of development tools for intended specifically for web development. They range from text editors to full IDE's, allow different levels of customization, and can be free or paid. Unfortunately, powerful tools are of little use for web development because JavaScript's weak typing makes static analysis and automatic refactoring almost impossible. One of the best results of using TypeScript as the main development language of Web ValueCharts (WVC) is that resolves such issues by enforcing strong typing and OOP style programming. What follows is a short list of tools recommended for developers working on WVC' typescript code base.

## Sublime Text:

Sublime Text is a powerful and customizable text editor that can be used to write code and markup. It has excellent indexing and search features, multi-line editing, and is cross platform. Sublime also has a plugin that adds a package manager, which allows community made plugins to be added to Sublime Text as desired. The large size of the Sublime Text community and the vast number of available packages are really what make Sublime the best editor available. Sublime Text licenses are not free, but an unlimited evaluation period is allowed. The full version can of the editor can be used during this evaluation period at the cost of an occasional reminder to purchase a licence. 

Sublime Text can be obtained from [here] (https://www.sublimetext.com/3)

Instructions on how to obtain Package Control can be found [here] (https://packagecontrol.io/installation) 

## Recommended Sublime Packages

All the following plugins can be installed using Package Control by:

 1. Hitting: CTRL + Shift + P
 2. Typing "install" into the command palate
 3. Hitting: Enter
 4. Typing the name of the desired package.
 5. Hitting: Enter

### TypeScript

The creators of TypeScript, Microsoft, have built an excellent package for Sublime Text that gives it many IDE style features. It adds automatic formatting for TypeScript files, project wide renaming, reference and definition finding, intelligent auto-suggestion for method and class names, method signatures pop-ups, error linting (which includes import statements), and TypeScript compilation from within the editor. Overall, it is an absolutely necessary package for doing anyone doing TypeScript development with Sublime Text that lets developers take advantage of the languages features.

See this [page] (https://github.com/Microsoft/TypeScript-Sublime-Plugin) for more information about the TypeScript package.


### File Header

**File Header** is a small package that automatically adds headers to newly created files. These headers contain author name, creation time, last author to modify, and time of modification by default and can be customized heavily. File headers  prove themselves extremely useful when collaborating on a project the size of WVC.

See this [page] (https://github.com/shiyanhui/FileHeader) for more information.

### Modific

**Modific** is a package that adds Git related functionality to Sublime Text. It adds visual indicators for lines of code that have changed since the last commit, allows Git diffs to be seen within Sublime Text, and allows modifications to be reverted line-by-line.  

See this [page] (https://github.com/gornostal/Modific) for more information.


## Window's Bash Implementation

Developing WVC requires using a Bash-style command line. MacOS and Linux distributions both come with command lines that are more than sufficient, Terminal for MacOS, and Bash itself for Linux. Windows ships with **Command Prompt**, which is a MS-DOS-style command line. **Command Prompt will work for most, but not all, WVC development tasks. For instance, developers using a DOS style command line may have issues updating WVC' production server as it is an Ubuntu distribution of Linux. Therefore, it is recommended that Windows developers obtain a Bash-style command line. 

### Cygwin

**Cygwin** is the classic bash application for Windows. It is simple, reliable, used by a large community. It does not provide any of the enhanced productivity tools that other Bash implementations for Windows do. It can be downloaded from [here] (https://cygwin.com/install.html).

### CASH

**CASH** is a cross platform implementation of Linux commands using NodeJS and ES6. It is more configurable than Cygwin and can be easily installed using NPM (see [NPM] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#npm) in the list of project tools). See the [Github page] (https://github.com/dthree/cash) for more information.


## Development Browser

Web development requires constant browser use. New features and changes to existing to existing features must be viewed in the browser and actively used to test functionality and usability. The most common workflow in web development is to make a change, and then to immediately view that change in the browser to make sure it works properly. In the case where changes do not work as intended, the browser provided development tools can be instrumental in discovering and resolving the root cause. This makes the choice of development browser an important one for efficiency and ease of programming.

Browser choice should also be influenced by level of compliance to the HTML standard. All browsers meet the HTML5 standard to varying degrees; no browser meets standard entirely. Browser compliance is important because it measures the level to which standard Web APIs work defined as well as the degree of support for cutting edge features. Browsers with poor HTML5 compliance lack support for features like **websockets**, and **object URLs** that are used by WVC.


### Chrome

**Chrome** is the best browser for Web Development. It is the most HTML5 compliant browser currently available (according to [here] (https://html5test.com/results/desktop.html)), and provides excellent development tools including a network monitor, debugger, real-time DOM editor, and interactive console (See [Development Tricks and Common Mistakes] (https://github.com/ValueChart/WebValueCharts/wiki/Development-Tricks-Common-Mistakes) for information on using the console). **Chrome** has been the main development browser for WVC, and is the application's target browser.


### Firefox

**Firefox** is a good development browser that is almost as HTML5 compliant as **Chrome**. It also has a network monitor, debugger, real-time DOM editor, and interactive console within its suite of development tools, although they are less well built than **Chrome's**. Firefox is not the target browser of WVC, but its similarity means that it works almost as well.


### Edge and Safari

**Edge** and **Safari** are both poor choices for a development browser. They are not as HTML5 compliant than **Chrome** and **Firefox**, with **Safari** being especially poor in this respect. Both browser's are a bad development targets because their market share is small when compared to that of **Chrome** and **Firefox**.



