## Frameworks

### Angular 2

#### Description

Angular 2 is a framework for building single-page web applications in TypeScript, JavaScript, or Dart. It provides a complete suite of tools for creating front-ends, which includes client-side routing, XHR methods, template generation, two-way data binding between templates and application code, and testing support. Angular is also extremely fast and outperforms competitors such as **React** and **BackboneJS**.

Angular 2 has an opinionated approach to organizing code and allows developers to use three main “containers” to organize their applications. **Services** are used to contain business logic and program state and can be dependency injected as application-wide singletons or used as instances. **Components** implement and contain controller logic for UI components and are responsible for the template generation and two-way data binding mentioned above. Finally, **directives** contain logic for programmatically manipulating the DOM and adding custom functionality to HTML. These organizational constructs are excellent more as a result of how opinionated they are than any innate utility; web development projects are difficult to organize and consistent framework guidance is extremely useful. 

Angular 2 benefits from a strong community of developers that are migrating their applications from Angular 1, which is the previous and markedly different version of the framework. The size of framework's community is surprising as it is still in development and has not yet had a full release. A dedicated team at Google is responsible for most of framework's development. The project is open-source.

#### Usage

Web ValueCharts' (WVC) client is built using Angular 2. The entire front-end of the application, with the exception of the model classes, is organized into Angular components, services and directives, which gives it a strict and understandable organization. The templates provided by Angular components are heavily utilized by the application for implementing dynamic behavior, and Angular services are used as both utility and data containers across the application. Angular directives are used exclusively by WVC for organizing the implementations of its core visualizations. The native change detection support provided by Angular directives has proved integral to the operation of these parts of the application. Other framework features are used as well; client-side routing provides deep-linking to the application and enables clean navigation, while Angular 2's XHR methods are used for all client requests to WVC server. 


#### Resources

Please see Angular's [Introductory Guide](https://angular.io/docs/ts/latest/guide/) for an excellent overview of the framework.

Detailed introductions to important Angular features can be found at Angular's [Developer Guide](https://angular.io/docs/ts/latest/guide/ngmodule.html).

Finally, an excellent resource for writing Angular component templates is the [Directive Cheat Sheet](https://angular.io/docs/ts/latest/guide/cheatsheet.html).

### SystemJS

SystemJS is a module loader for client-side applications that allows source files and dependencies to be loaded dynamically when needed. It can load any module format and supports both ES6 and NodeJS syntax.  WVC uses SystemJS to resolve the import and export statements that are standard TypeScript language conventions. WVC uses the "systemjs.config.js" to configure SystemJS and register package URLs. Please see the development guide page on [Modules and Package Resolution](https://github.com/ValueChart/WebValueCharts/wiki/Compilation#modules-and-package-resolution) for information on how SystemJS is used to resolve WVC dependencies in the browser.  

The documentation for SystemJS can be found at its [Github Page](https://github.com/systemjs/systemjs).


## Libraries

### RxJS

RxJS, or Reactive-Extensions, is a JavaScript library that implements the observable pattern in order to accomplish asynchronous tasks. It is designed to replace event and promise based libraries with functional-style data streams. RxJS is a peer dependency of Angular 2, which uses the library to simplify asynchronous XHR requests. WVC uses RxJS observables to handle HTTP requests, trigger validation in the Create workflow, and as the basis of the (Renderer Pipeline)[https://github.com/ValueChart/WebValueCharts/wiki/Renderer-Pipeline].

The documentation for RxJS can be found at its [Github Page](https://github.com/Reactive-Extensions/RxJS).

### d3

#### Description

d3 is a data driven library for creating and manipulating DOM elements. It allows arbitrary data to be used to create, transform, and style SVG elements, and also provides high level constructs such as scales, custom event emitters, drag-and-drop events, and animations. The basic unit of d3 is the selection, which is a collection of SVG elements that are bound to data. The data behind a selection is used to position, style and transform the SVG elements in that selection. This makes d3 extremely suitable for implementing visualizations in a web application setting because it provides a natural mechanism for data to define the application's DOM.

#### Usage

WVC uses selections to create and manipulate all of the SVG elements that makeup WVC' visualizations in specific ".renderer" files, and the drag-and-drop it provides is behind many of those visualizations' interactions. ".interactions" files are responsible for implementing these interactions. Additionally, d3 is used frequently across the application for accessing and manipulating specific DOM elements as required.

#### Resources 

The d3 API reference can be found at d3's [Github Wiki](https://github.com/d3/d3/blob/master/API.md).

The tutorials provided by d3 can be can also be found on the [Github Wiki](https://github.com/d3/d3/wiki/Tutorials).

This list of [d3 examples](https://github.com/d3/d3/wiki/Gallery) is useful for determining how to accomplish specific functions with d3.

### JQuery

JQuery is a common web Library used to programmatically select DOM elements. It differs from d3 in that it does not provide any functionality for manipulating large numbers of elements effectively. JQuery is a peer dependency of Toastr, and Bootstrap.

The API documentation can be found at [JQuery's Website](http://api.jquery.com/).

### Toastr

Toastr is a simple JavaScript library for creating and displaying toast notifications to users. Toast notifications are pop-ups displayed in the corner of a browser to unobtrusively indicate application changes. They are used by WVC across the application, especially where banner-style warnings cannot be easily displayed.

Documentation for Toastr can be found at its [Github Page](https://github.com/CodeSeven/toastr).

### Bootstrap

Bootstrap is a CSS library for developing user interfaces. It provides a large collection CSS classes for common UI elements like buttons, headers, navigation bars, tables, etc. More complicated functionality is provided by a JavaScript plugin for JQuery. 

More information about Bootstrap can be found at its [Website](http://getbootstrap.com/).

### Lodash ( ```_``` )

Lodash is a modular JavaScript utility library. It is best thought of as a kind of standard library for JavaScript that provides extremely useful functions for objects, arrays, and primitives. WVC often uses Lodash for its performant implementation of deep comparisons (```_.isEqual()```) and object cloning (```_.clone()``` and ```_.cloneDeep()```).

See the (API Documentation)[https://lodash.com/docs/4.17.4] for more information.