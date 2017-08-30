### ahead-of-time Compilation

One of the less obvious aspects of the Angular framework is that Angular Components must be compiled. This compilation is **not** the same as compiling the TypeScript source files for the components into JavaScript. Rather, this compilation is how Angular merges a Component's _Class_ with its HTML _Template_ to create the actual markup file that is displayed to users. By default, Angular does this compilation just before displaying the application to a user and it does it locally. What this means that the application files are sent to every user, and compiled in their browser before showing the application. Angular calls this just-in-time compilation for obvious reasons. The advantage of just-time-compilation is that it is configured by default and requires to no effort to use. The large disadvantage is that it is **really** slow, which makes loading the application slow. A basic tenant of web design is that users hate long loading times.

The obvious solution to long in-browser compile times is to compile the Angular Components before hosting the application. The pre-compiled Components are then delivered to users and the just-in-time compiler is never used. For similarly obvious reasons, Angular calls this ahead-of-time compilation. Ahead-of-time and just-in-time compilation are actually done by the exact same compiler - just their tooling and configuration are different. Although Angular never seems to mention this fact, ahead-of-time compilation is actually stricter than the just-in-time compilation. Furthermore, just-in-time compilation will "survive" many errors that cause ahead-of-time compilation to crash. What follows is an inexhaustive list of these errors:

#### ahead-of-time Compiler Errors:
- Accessing a non-public field in a Component Class from that Component's template. 
  - The template is considered external, so the field must be made public.
- Accessing a field on some Class instance when the field has not been declared by the Class.
  - This is especially true for templates, where these errors are silent w.r.t the TypeScript Compiler.
- Calling a method on some Class instance when the method has not been declared by the Class.
  - Same as directly above.

Furthermore, almost any TypeScript compiler error will cause the ahead-of-time compilation to fail. This is unlike the TypeScript compiler itself which is designed to compile as best it can despite errors.

### Running the ahead-of-time Compiler

The ahead-of-time compiler is configured using a modified TypeScript config file called `tsconfig-aot.json`. The config file specifies the application entry points, which are `main.production.ts` and the app module definition file, `app.module.ts`. `main.production.ts` is a special main file that bootstraps the application especially so-as to work with ahead-of-time compilation. 

The Angular command line tools must be installed to run the ahead-of-time compiler. Do this with:

    npm install @angular/compiler-cli @angular/platform-server --save

Then, the ahead-of-time compiler can be run with:

    ngc -p tsconfig-aot.json

Running the ahead-of-time compiler will create and populate the ```aot``` directory in the project's base directory. `aot` contains the pre-compiled Angular components. 

See [Angular.io](https://angular.io/guide/aot-compiler) a much more detailed discussion of Angular's ahead-of-time compilation.

### Bundling the Pre-Compiled Application

Once the `aot` directory is created and populated with pre-compiled Components, the next step is to bundle the client code together the its dependencies into a single file. This file is `client\build.js`. It is now useful to note that change 2. in the list of production changes above modifies the `index.html` file to serve build.js. This is as opposed to using SystemJS to dynamically manage file requests like development version of `index.html` does. 

**Rollup** is the tool used to bundle the client code together into a single file. Rollup is complex, but better documented than other module bundlers like **WebPack**. See (rollupjs.org)[https://rollupjs.org/] detailed information about the tool. What follows is brief discussion of the details relevant to WVC.

The Rollup configuration file is called ```rollup-config.js``` and lives in the main project directory. The configuration file defines the entry point for the build: `main.production.js`. The bundler starts at this file and follows import statements to discover all the source and dependency files that must be included in the bundle. The bundler performs an action called tree shaking while it does this. Tree shaking is when code (either in source files or dependencies) that is not used by the application is removed from the bundle to decrease its size. Rollup is generally good at discovering what exported methods, classes, etc. WVC uses. However, it does fail in some cases. In these cases it is necessary to include the required exports by name in ```rollup-config.js```. So far, WVC has only had to do this for **Lodash**.

#### Running Rollup

Starting from the main project directory, the client side can be bundled using Rollup with the command:

    rollup -c rollup-config.js

It is most common to execute the above command only after running the ahead-of-time compiler. For convenience, a NPM alias that does this has been created. Simply execute:

    npm run build
