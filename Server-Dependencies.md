
Web ValueCharts' (WVC) server-side dependencies have a constant theme; they all provide high-level ways of accomplishing common server development tasks. NodeJS is an excellent platform, but it is a low-level environment that provides few simplifying constructs. Building servers easily, quickly, and cleanly in NodeJS requires frameworks and libraries that hide Node's complexity with high level objects. All of the libraries below have been chosen because they are lightweight, expressive, but simple, and widely used by the web development community.


## Frameworks

### ExpressJS

#### Description 

NodeJS is essentially a runtime environment for JavaScript, and building a server-side application with it requires an immense amount of work unless a framework is used to streamline the process with high-level constructs. ExpressJS is a lightweight, minimalist framework for building NodeJS web applications, that provides a full set of features for building server-side and full stack (meaning both and server and client) apps. It has native methods for creating HTTP endpoints that save developers from working with low-level NodeJS APIs, and uses an abstraction called the middleware stack to define how these routes are handled. The structure of ExpressJS allows libraries of middleware created by other developers (such as express-ws) to be easily integrated into an application. This is especially beneficial because ExpressJS is the most frequently used NodeJS server framework and posses an active community of developers.

Middlewares are functions that are called as a part of handling an HTTP request to a route defined using ExpressJS. The middleware functions for a particular route are always called in the order that they are defined, and they all have access to both the request and response objects. Every middleware function in the stack will be called until one ends ends the request by sending the response object to the client, or the stack is empty. An empty middleware stack occurs when no middleware has properly handled the request, and usually indicates a 404: Not Found error. 
   

#### Usage

WVC uses ExpressJS to construct its lightweight server-side application. Similarly to how Angular 2 is used by the client-side application, ExpressJS gives structure to the backend and provides it with useful, high-level constructs. All of WVC' custom HTTP endpoints are defined using ExpressJS and the framework is also used to define and start the server itself.


#### Resources

A useful guide for learning ExpressJS can be found at its [website] (https://expressjs.com/en/guide/routing.html).

The extremely useful ExpressJS API reference can be found at the same [website's API page] (https://expressjs.com/en/4x/api.html).

## Libraries

### Passport

#### Description

Passport is an authentication middleware library for ExpressJS. Authentication in the context of WVC refers allowing users to log in/out and verifying that they are logged in/out when necessary. Passport implements different kinds of authentication using "strategies", which are modules that be imported and used by Passport. These modules include the **local** strategy for logging in/out with a username and password, the **OAuth** strategy for logging in/out using Facebook, Google, Twitter or other accounts, and the **OpenID** strategy for logging in/out with OpenID accounts. 

The main feature of Passport is that it handles the difficult aspects of authentication while leaving the important details to be configured by developers. For instance, developers are responsible for finding whether users actually exist in order to log them in, but passport handles creating user session cookies once this is complete. Passport also handles parsing authentication cookies stored in request headers, attaching authentication details to request objects, and invalidating session and authentication cookies when required. Finally, it provides middleware for automatically handling login, and account creation requests. This multitude of features allows developers to focus on when/what users should be authenticated, rather than how it should be done.

#### Usage

WVC uses Passport's local strategy to implement its own log in/out authentication. The loading and initialization of Passport is done in "WebValueCharts.ts", while the actual configuration is done in "auth.ts". "auth.ts" configures two different local strategies: local-signup for creating new users, and local-signin for logging in existing users. It configures user sessions using Passports default serialization and deserialization functions. The route definition file Users.routes.ts defines the login, logout, and account creation routes. These are directly handled by Passport middleware.

#### Resources

The documentation for Passport is misleading and generally poor, especially for developers that are unfamiliar with web development. It can be found at the [Passport website] (http://passportjs.org/docs/configure). Referring to "Auth.ts" and "WebValueCharts.ts" while reading the documentation is strongly recommended in order to understand how the library is **actually** applied.

### express-ws

#### Description

express-ws is an ExpressJS middleware implementation of the WebSocket protocol. The WebSocket protocol is a web protocol for a full duplex, persistent connection between a server and a client. express-ws defines a new HTTP method called **ws** that it attaches directly to the ExpressJS application instance. This allows for WebSocket routes be easily defined in the same manner as other HTTP routes and maintains style coherence across the application unlike using another implementation of the WebSocket protocol. express-ws is based on the highly successful [ws] (https://github.com/websockets/ws).

#### Usage

WVC uses express-ws to create the Host WebSocket connection used for hosting ValueCharts. Express-ws is configured and the host endpoint is defined in "WebValueCharts.ts", but the handler for the endpoint is defined in "Host.routes.ts".


#### Resources

The documentation for express-ws can be found at its [Github Page] (https://github.com/HenningM/express-ws). 

The documentation for ws is also useful in understanding how express-ws works and be found at the ws [Documentation Page] (https://github.com/websockets/ws/blob/master/doc/ws.md).

The Mozzila Developer Network has very useful web pages on the [Web API for WebSockets] (https://developer.mozilla.org/en/docs/Web/API/WebSocket) and on [Using WebSockets] (https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_client_applications).

### Monk

Monk is a simplifying layer around the MongoDB API for NodeJS. It provides command buffering, uses modern promise-based callbacks, and connects to MongoDB servers with a single statement. WVC uses Monk for all its database queries.

The documentation for Monk can be found at [here] (https://automattic.github.io/monk/index.html). 

Developers will find that the documentation for MongoDB's API is often required when working with Monk because it really is just a simplifying layer. The MongoDB documentation can be found at [MongoDB's Github Page] (http://mongodb.github.io/node-mongodb-native/2.0/api/index.html)
