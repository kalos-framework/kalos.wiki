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





