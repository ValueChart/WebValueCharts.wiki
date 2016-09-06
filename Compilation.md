The Web ValueCharts (WVC) client and server are both written in TypeScript. TypeScript is a object-oriented, typed language that is compiled to JavaScript by the TypeScript compiler. TypeScript cannot be run be by browsers or NodeJS, meaning that the WVC source code must be compiled before the project can be deployed locally or in production. The static type and error checking that the TypeScript compiler does during compilation makes this extra step more than worth the added complexity. 

Please see this [page] (https://github.com/ValueChart/WebValueCharts/wiki/Project-Tools#typescript) for more information about WVC's use of TypeScript.


## Typings Files

While WVC is written in TypeScript, the vast majority of libraries, frameworks, and plugins for web development are written in JavaScript. These JavaScript libraries integrate without issues into compiled TypeScript, but they pose a problem for the compiler during its static analysis of the source code. The TypeScript compiler is unable to analyze imported JavaScript libraries or their usages in the WVC source code because they lack type declarations. The solution to this is typings files. Typings files also solve package resolution issues for the TypeScript compiler (see below). 

Typings are special declaration files that provide module, and type definitions for existing JavaScript packages so that they can be type checked properly by the TypeScript compiler. Typings files always use the .d.ts and are automatically discovered by the compiler during compilation. A significant number of typings files have been created by the TypeScript community in order to facilitate adoption of language. The large collection of typings files is created and curated by the github page called [Definitely Typed] (https://github.com/DefinitelyTyped/DefinitelyTyped). The majority of typings used by WVC come from this page.

Because the WVC project is of a significant size and has a large number of JavaScript dependencies, it uses a specific tool to manage its typings files called **Typings**. **Typings** is a NodeJS based tool that facilitates discovering and installing typings files for specific packages. It uses the manifest file named "typings.json" to track the typings files required by a project. 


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

TypeScript uses ES6 style modules to help organize code more effectively. ES6 style modules enable TypeScript files to export and import class and interface definitions, objects, and primitives. This encourages source code to be organized into multiple files without requiring their contents to be injected into the global namespace using HTML "script" tags. However, ES6 modules are only a recommendation and have not yet been implemented by the major browsers. So, while module imports and exports appear to work at compilation time, a special package loader is required for them to actually function in the browser. This package loader is the SystemJS library. An important takeaway from this is that package resolution is a two stage process for TypeScript projects. The TypeScript compiler attempts to resolve the import and export statements with the TypeScript modules/packages it is aware of, and then SystemJS actually resolves packages and fulfills statements in the browser at runtime.

### TypeScript Package Resolution

TypeScript package resolution is done at compile time and is based on file paths and global modules. It does not actually do any importing or exporting of packages; it only checks to see if the packages or file exists, and if all export and import statements match. TypeScript package resolution is useful because it can catch errors that will occur during resolution in the browser. However, error free compilation does not preclude errors at runtime.

Import statements for WVC source files always use relative file paths for simplicity, and are resolved by the TypeScript compiler by looking up the file and checking its exports. Resolution is successful if the export statements match the import statements, and fails if they do not. Failed resolutions for source files are expressed as errors in the terminal when compilation ends. 

Import statements for other TypeScript packages and JavaScript packages are based on global modules. Global modules are modules, or module definitions that are "globally" declared so that the TypeScript compiler is aware of them during compilation. Most TypeScript packages are released with global module declarations (Angular 2), while JavaScript packages are not. Typings files installed using the **Typings** tool are global module definitions, and installing typings files for a JavaScript package is what allows the TypeScript compiler to resolve import statements for that package. It is very important to realize that package resolution by the compiler depends on the existence of a global module declaration, and not on whether the package actually exists. Typings files must always be installed for a JavaScript package (usually immediately after the package is retrieved using NPM or Bower) in order for it to be correctly found at compilation time. 


### SystemJS Package Resolution

As mentioned earlier, SystemJS is the library WVC uses to resolve packages in browser. SystemJS loads modules as needed at runtime, and is compatible with multiple JavaScript import syntaxes, including ES6, and NodeJS. SystemJS uses the "systemjs.config.js" file for configuration and package registration, and is initialized in the project's "index.html" file. SystemJS only handles resolution for the client. Resolution of server dependencies at runtime is done by NodeJS.

SystemJS automatically handles WVC's source file imports by resolving the relative paths and requesting the proper files from the server. No effort is required for SystemJS to properly handle relative file path based import statements. Additionally, the TypeScript compiler will often catch any resolution issues for source files before they occur in the browser because it also uses on file paths for this (see above).

Resolving libraries and other packages using SystemJS is more complicated and requires that they be registered in the "systemjs.config.js" file. Registration associates a package name, which must be the same as the module name used by TypeScript, with a file path and optionally an index file. This registration must be done for SystemJS to correctly import the package at runtime. This is the main different between TypeScript and SystemJS' package resolution methods. The TypeScript compiler can find a package when a global module definition exists while SystemJS requires that the actual source files exist and that they have been registered.

Errors finding packages that occur in the browser always indicate issues with SystemJS. Please see the [Common Mistakes] (https://github.com/ValueChart/WebValueCharts/wiki/Common-Mistakes) page for more information about errors that are caused by SystemJS failing to resolve libraries or files.  


## Compiling the Project

The TypeScript compiler must be globally installed before it can be used. This can be done using NPM with the following:

    npm install typescript -g

Compiling all of WVC's TypeScript files can then be done using the single command:

    tsc

This will produce two new types of files in the project: .js and .js.map files. .js files are the JavaScript files produced by compiling the TypeScript files and are what will be executed by the browser or NodeJS. .js.map files are mappings between the .ts files and the .js files they are compiled into. Browsers use these files to display TypeScript source files in their consoles instead of JavaScript files produced by the compiler.

The TypeScript compiler will compile all files even if it encounters errors. This is because some errors, especially those related to type checking and library resolution, will not have an effect on the project when it is run. It is important to resolve these issues regardless.

### TypeScript Compiler Configuration

The WVC project has a tsconfig.json file that defines the TypeScript compiler's settings. It sets which of the project directories are to be compiled and which are to be left alone, defines what level of error checking the compiler should do, and defines how to convert certain TypeScript language features into JavaScript. An important setting in this file is "noImplicitAny". "noImplicitAny" causes the TypeScript compiler to throw errors when it encounters typeless variables if it is enabled. This is a controversial setting in the community, but it does enforce better coding standards and is currently enabled by WVC.

See the [TypeScript Compiler Documentation] (http://www.typescriptlang.org/docs/handbook/tsconfig-json.html) for more information about configuring the TypeScript compiler.
