In triggers, methods are just triggered once when `ontrigger` called with same condition. If there are multiple conditions, it will wait another conditions to be called before executing registered function.

See [Events](events) if you're looking for permanent event registration.


## Setting triggers

Usage: **$l.triggers.set(_condition_, _callback_[, _state_])**

```js
$l.triggers.set('condition1', function() { console.log('test'); });
```

## Triggering

Usage: **$l.triggers.ontrigger(_condition_[, _args_])**

```js
$l.triggers.ontrigger('condition1');
```

prints: `test`

## Multiple triggers

```js
$l.triggers.set(
    [ 'condition1', 'condition2' ],
    function() { console.log('test1'); }
);
$l.triggers.set(
    'condition2',
    function() { console.log('test2'); }
);

$l.triggers.ontrigger('condition1');
// prints nothing
$l.triggers.ontrigger('condition2');
// prints test1
// prints test2

```
