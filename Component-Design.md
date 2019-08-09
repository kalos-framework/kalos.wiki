# Component Design

Let's talk about component design and decision why we choose them.

- [Event Emitter (Observer, Singleton)](#event-emitter-observer-singleton)
- [HTTP or HTTP/2? (Strategy)](#http-or-http2-strategy)
- [Server as Router (Proxy)](#server-as-router-proxy)
- [Middleware Pipeline (Chain of Responsibility)](#middleware-pipeline-chain-of-responsibility)
- [Middleware (Decorator)](#middleware-decorator)
- [Middleware HOC (Factory)](#middleware-hoc-factory)
- [View Engine (Bridge)](#view-engine-bridge)


## Event Emitter (Observer, Singleton)

Event Emitter is an important component in Kalos framework. Its role is to allow any part of framework and web app to watch for any event. This is a cross-cutting concern solution.

For example, developers might want to listen on framework event like when router is about to dispatch, developers want to do something in extra beforehand.

The API of Event emitter is pretty simple:

```js
class EventEmitter {
    // to subscribe
    on(event, handler) {}
    // to unsubscribe
    off(event, handler) {}
    // to fire event
    emit(event, ...data) {}
}
```

Since we don't want to pollute the framework with a lot of emitter (publishers) that might slow down server performance and memory leak, we reduce to one single `EventEmitter` instance only. Only one single source of events, so that developers can control incoming and outgoing events.

This is how singleton Event Emitter exported.

```js
export default new EventEmitter();
```

## HTTP or HTTP/2? (Strategy)

Depending on business requirements, developers can decide to use HTTP or HTTP/2. 

Kalos provides the switch of HTTP version out of the box through server init configuration.

```js
const server = new Kalos.Server({
    httpVersion: '2'
});
```

The value of `httpVersion` option:

- `1`: use HTTP, enable by default.
- `2`: use HTTP/2.


## Server as Router (Proxy)

Router is one among core components that build up Kalos framework, it follows it roles (Single Responsibility) to manage all server routes. 

However, there is a vague border to see the differences between Server and Router, because in a sense, a server route is a route in router. Can't we just consider that Server can act like Router? 

Therefore, we design Server to look like a Router by providing the same interface that Router has. In other words, Server is a Proxy of Router.

Following lines of code are equivalent:

```js
server.get('/', homeHandler); // (1)
router.get('/', homeHandler); // (2)
```

However, at (2), developers need to register Router into Server, which will take an additional line of code to achieve that.

## Middleware Pipeline (Chain of Responsibility)

As you see in the architecture design, middleware is just a list of handlers that follows one to another. Therefore, we make use of CoR to achieve this.

This is how it is implemented.

```js
dispatch(req, res, done) {
    emitter.emit('Middleware:dispatch', req, res);

    const iterator = (index) => {
        if (index >= this.stack.length) {
            log("finish middleware, calling router....");
            emitter.emit('Middleware:dispatch:success', req, res);
            return done(req, res);
        }

        try {
            this.stack[index].call(this, req, res, () => {
                emitter.emit('Middleware:dispatch:next', index);
                iterator.call(this, ++index);
            });
        } catch (e) {
            log("middleware error: %o", e);
            emitter.emit('Middleware:dispatch:error', e);
            return done(req, res, e);
        }
    };

    iterator.call(this, 0);
}
```

It might look a bit confusing for anyone new to Javascript in functional and dynamic programming style.

In Javascript, a function itself is an object, so we can pass it as a parameter on function call. It means the next middleware in chain will be triggered as the last parameter when we call middleware from the stack.

## Middleware (Decorator)

Middleware is used to allow developers provide extra features to the framework if necessary.

As mention in middleware signature:

```js
function MIDDLEWARE(req, res, next) {
   // code here
}
```

Two objects that go through the middleware pipeline are `req` and `res`. They are mutable object and developers can decorate them with any extra functionalities.

Following is one example to provide a redirect function by decorating `res` object.

```js
export default function (req, res, next) {
    res.redirect = (statusCode = 302, url) => {
        res.writeHead(statusCode, {
            'Location': url
        });
        res.end();
    };

    next();
}
```

After middleware registration, all route handlers can use above `res.redirect()` function.

## Middleware HOC (Factory)

All middleware should follow the same interface; however, each type of middleware might need different options for creation. Therefore, an object factory is required. In Javascript or functional programming, it is called `Higher-Order Component`, or **HOC**.

This is one example of which we use to create an instance of static file serving middleware.

```js
export default function (options = {}) {
    let opts = options || {};
    opts.source = opts.source || path.resolve(__dirname);

    return (req, res, next) => {
        // parse URL
        const parsedUrl = url.parse(req.url);
        // extract URL path
        const sanitizePath = path.normalize(parsedUrl.pathname).replace(/^(\.\.[\/\\])+/, '');
        let pathname = path.join(opts.source, sanitizePath);

        if (fs.existsSync(pathname) && fs.lstatSync(pathname).isFile()) {
            fs.readFile(pathname, function (err, data) {
                if (err) {
                    // console.log('error serve: ' + err);
                    next();
                }
                // based on the URL path, extract the file extention. e.g. .js, .doc, ...
                const ext = path.parse(pathname).ext;
                // if the file is found, set Content-type and send data
                res.setHeader('Content-type', mimeType[ext] || 'text/plain');
                res.end(data);
            });
        } else {
            next();
        }
    };
}
```

## View Engine (Bridge)

When we build Kalos, we didn't want to provide any new templating engine. Instead, we prefer the flexibility to use any templating engines in NodeJS ecosystem, such as: `ejs`, `pug`, `handlebar`...

At the moment, we have two parts (abstraction) that are likely to render template: `View`, `Response`. The actual renderer are external templating engines that is to be configured into framework, should contains at least one function signature:

```js
render(template, data, options) {}
```

The render implementation in View class:

```js
class View {
    render(template, data, options) {
        let opts = !!options ? Object.assign({}, this.options, options) : this.options;
        return this.engine.render(template, data, opts);
    }
...
}
```

The render implementation in Response object, which is decorated as a middleware.

```
export default function (config = {}) {
    /**
     * config = {
     *    engine: ViewEngine
     *    source: path of view directory
     *    ext   : extension of view file to parse
     * }
     */
    return (req, res, next) => {
        res.render = (template, data, options) => {
            let opts = !!options ? Object.assign({}, options) : {};
            return config.engine.render(template, data, opts);
        };
    }
}
```

Their template engine config is quite straight-forward.

```js
const pugEngine = require('pug');

/** usage with `Response` **/
server.use(mwResponseRender({ engine: pugEngine }));

/** usage with `View` **/
server.viewEngine({ engine: pugEngine }); // view is init from Server component.
```

If there is any template engine that developers want to use but it doesn't expose `render()` function. We can provide **an Adapter** by decorating the `Response` object in middleware. And that is a very easy task in Kalos.






