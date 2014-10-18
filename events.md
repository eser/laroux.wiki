Events always calls registered functions whenever `invoke` method called with same event name.


## Document Ready Event

Usage: **$l.ready(_fnc_)**

```js
$l.ready(function() {
    console.log('document loaded.');
});
```


## Subscribing to an event

Usage: **$l.events.add(_event_, _fnc_)**

```js
$l.events.add(
    'test',
    function() { console.log('tested'); }
);
```


## Invoking an event

Usage: **$l.events.invoke(_event_)**

```js
$l.events.invoke('test'); // outputs 'tested'
```