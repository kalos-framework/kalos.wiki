# Component Design

Let's talk about component design and decision why we choose them.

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







