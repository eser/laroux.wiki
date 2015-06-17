Deferred object manages the state of completed operations, and utilizes construction of event-driven callback queues.

### Constructing a deferred object

Usage: **new $l.deferred()**

```js
var promise = new $l.deferred();
promise.done(function (x) { console.log('result is ' + x); });

setTimeout(function () { promise.resolve(5); }, 200);
```