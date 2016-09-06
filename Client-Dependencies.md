## Frameworks

### Angular 2

#### Description

Angular 2 is a framework for building single-page web applications in TypeScript, JavaScript, or Dart. It provides a complete suite of tools for creating front-ends, which includes client-side routing, XHR methods, template generation, two-way data binding between templates and application code, and testing support. Angular is also extremely fast and outperforms less extensive competitors such as **React** and **BackboneJS**.

Angular 2 has an opinionated approach to organizing code and allows developers to use three main “containers” to organize their applications. **Services** are used to contain business logic and program state and can be dependency injected as application-wide singletons or used as instances. **Components** implement and contain controller logic for UI components and are responsible for the template generation and two-way data binding mentioned above. Finally, **directives** contain logic for programmatically manipulating the DOM and adding custom functionality to HTML. These organizational constructs are excellent more as a result of how opinionated they are than any innate utility; web development projects are difficult to organize and consistent framework guidance is extremely useful. 

Angular 2 benefits from a strong community of developers that are migrating their applications from Angular 1, which is the previous and markedly different version of the framework. The size of framework's community is surprising as it is still in development and has not yet had a full release. Although Angular 2's is technically open source, a dedicated team at Google is responsible for most of the actual development work. This is the an excellent organization for users of the framework because it combines free availability of the source code with the dedicated support of an industry run project. 

#### Usage

Web ValueCharts' (WVC) client is built using Angular 2. The entire front-end of the application, with the exception of the model classes, is organized into Angular components, services and directives, which gives it a strict and understandable organization. The templates provided by Angular components are heavily utilized by the application for implementing dynamic behavior, and Angular services are used as both utility and data containers across the application. Angular directives are used exclusively by WVC for organizing the implementations of its core visualizations. The native change detection support provided by Angular directives has proved integral to the operation of these parts of the application. Other framework features are used as well; client-side routing provides deep-linking to the application and enables clean navigation, while Angular 2's XHR methods are used for all client requests to WVC server. 


#### Resources

Please see Angular's [Introductory Guide] (https://angular.io/docs/ts/latest/guide/) for an excellent overview of the framework.

Detailed introductions to important Angular features can be found at Angular's [Developer Guide] (https://angular.io/docs/ts/latest/guide/ngmodule.html).

Finally, an excellent resource for writing Angular component templates is the [Directive Cheat Sheet] (https://angular.io/docs/ts/latest/guide/cheatsheet.html).

## Libraries

### SystemJS

TODO

### RxJS

TODO

### d3

TODO

### JQuery

TODO

### Toastr

TODO

## Plugins

### Bootstrap

TODO

### Browser Shims

TODO
