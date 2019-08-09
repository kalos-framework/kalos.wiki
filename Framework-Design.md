Kalos framework is inspired mostly from the infamous NodeJS web server framework, [Express](https://expressjs.com/).

## Core Components

The framework composes of three core components:

* Router
* Middleware
* View

![Kalos framework architecture](https://github.com/kalos-framework/kalos/raw/master/kalos_framework_architecture.png)

All core components are managed under **Server** components.

## Middleware Processing

Kalos simplifies the request-response model by transform all processing handlers into one single unified API, called **Middleware**.

![Kalos Middleware Processing](https://github.com/kalos-framework/kalos/raw/master/kalos_middleware.png)

It is worth to mention that middleware is the heart of request-response processing. Developers can extend and provide more features to the app just by developing middlewares and inject into servers.

### Middleware Interface

Basically, middleware is just a function that has only three parameters.

```js
function (request, response, next) => {}
```

### Type of Middleware

There are three supported types of middleware:

- App-Level Middleware.
- Route-Level Middleware.
- Third-party Middleware.

#### 1. App-Level Middleware

They are middlewares that are registered and managed in **Server** component.

All incoming requests and outgoing responses will go through these App-Level middleware before returning to client.

#### 2. Route-Level Middleware

They are middlewares that are triggered before dispatching to route handler (controller). It only works on routes that have middlewares.

#### 3. Third-party Middleware

They are middlewares created externally as a library and can be injected into Kalos server. It can be used in any-Level.

