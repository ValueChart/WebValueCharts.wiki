## Frameworks

### ExpressJS

#### Description 

NodeJS is essentially a runtime environment for JavaScript, and building a server-side application with it requires an immense amount of work unless a framework is used to streamline the process with high-level constructs. ExpressJS is a lightweight, minimalist framework for building NodeJS web applications, that provides a full set of features for building server-side and full stack (meaning both and server and client) apps. It has native methods for creating HTTP endpoints that save developers from working with low-level NodeJS APIs, and uses an abstraction called the middleware stack to define how these routes are handled. The structure of ExpressJS allows libraries of middleware created by other developers (such as express-ws) to be easily integrated into an application. This is especially beneficial because ExpressJS is the most frequently used NodeJS server framework and posses an active community of developers.

Middlewares are functions that are called as a part of handling an HTTP request to a route defined using ExpressJS. The middleware functions for a particular route are always called in the order that they are defined, and they all have access to both the request and response objects. Every middleware function in the stack will be called until one ends ends the request by sending the response object to the client, or the stack is empty. An empty middleware stack occurs when no middleware has properly handled the request, and usually indicates a 404: Not Found error. 
   

#### Usage

Web ValueCharts (WVC) uses ExpressJS to construct its lightweight server-side application. Similarly to how Angular 2 is used by the client-side application, ExpressJS gives structure to the backend and provides it with useful, high-level constructs. All of WVC' custom HTTP endpoints are defined using ExpressJS and the framework is also used to define and start the server itself.


#### Resources

A useful guide for learning ExpressJS can be found at its [website] (https://expressjs.com/en/guide/routing.html).

The extremely useful ExpressJS API reference can be found at [expressjs.com/en/4x/api.html] (https://expressjs.com/en/4x/api.html).

## Libraries

### Passport

### express-ws

### Monk
