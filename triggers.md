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
