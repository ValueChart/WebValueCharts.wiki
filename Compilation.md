The Web ValueCharts (WVC) client and server are both written in TypeScript. TypeScript is a object oriented, typed language that is compiles to JavaScript by the TypeScript compiler. TypeScript cannot be run be by browsers or NodeJS, meaning that the WVC source code must be compiled before the project can be deployed locally or in production. The static type and error checking that the TypeScript compiler does during compilation makes this extra step more than worth the added complexity. 

Please see this [page] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#typescript) for more information about WVC's use of TypeScript.


## Typings Files

While WVC is written in TypeScript, the vast majority of libraries, frameworks, and plugins for web development are written in JavaScript. These JavaScript libraries integrate without issues into compiled TypeScript, but they pose a problem for the compiler during its static analysis of the source code. The TypeScript compiler is unable to analyze imported JavaScript libraries or their usages in the WVC source code because they lack type declarations. The solution to this is typings files. Typings files also solve package resolution issues for the TypeScript compiler (see below). 

Typings are special declaration files that provide module, and type definitions for existing JavaScript packages so that they can be type checked properly by the TypeScript compiler. Typings files always use the .d.ts and are automatically discovered by the compiler during compilation. A significant number of typings files have been created by the TypeScript community in order to facilitate adoption of language. The large collection of typings files is created and curated by the github page called [Definitely Typed] (https://github.com/DefinitelyTyped/DefinitelyTyped). The majority of typings used by WVC come from this page.

Because the WVC project is of a significant size and has a large number of JavaScript dependencies, it uses a specific tool to manage its typings files called **Typings**. **Typings** is a NodeJS based tool that facilitates discovering and installing typings files for specific packages. It uses the manifest file named "typings.json" to track the typings files required by a project. 

Please see this [page] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#typings) for more information about **Typings**.

### Installing the Typings Tool

**Typings** can be installed using NPM. However, **Typings** should already be installed as global package if the proper project setup detailed on the Installation and Setup Page has been followed. Use the following command to install typings:

    npm install typings -g

### Using the Typings Tool

The following command can be used to install all typings files registered in the "Typings.json" manifest. 

    typings install

This command is executed automatically when using "npm install" to install the WVC's NPM managed dependencies and should not be required if the proper installed and setup procedure has been followed.

Using **Typings** to locate and install new typings files is a simple process. First, the following command can be used to locate typings files for a given JavaScript package.

    typings search {package_name}

where {package_name} is the name of JavaScript package. This command will return a list of typings files along with the repositories that they are stored in, and the address of the owner of JavaScript package they are intended for. This web address should be used to identify the correct typings from the list. Once this has been done, the typings file can be installed using

    typings install {repository_name}~{typings_name} --save --global  

where {repository_name} is the name of repository the typings file is stored in, and {typings_name} is the name of the typings file.

## Modules and Package Resolution

### Modules

TypeScript uses ES6 style modules to help organize code more effectively. ES6 style modules enable TypeScript files to export and import class and interface definitions, objects, and primitives. This encourages source code to be organized into multiple files without requiring their contents to be injected into the global namespace using HTML <script> tags. However, ES6 modules are only a recommendation and have not yet been implemented by the major browsers. So, while module imports and exports appear to work at compilation time, a special package loader is required for them to actually function in the browser. This package loader is the SystemJS library. An important takeaway from this is that package resolution is a two stage process for TypeScript projects. The TypeScript compiler attempts to resolve the import and export statements with the TypeScript modules/packages it is aware of, and then SystemJS actually resolves packages and fulfills statements in the browser at runtime.

### TypeScript Package Resolution

TypeScript package resolution is based on 


### SystemJS Package Resolution




## TypeScript Configuration

TODO

## SystemJS Configuration

TODO

## Compiling the Project

TODO