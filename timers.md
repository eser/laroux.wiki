## Setting a timer

Usage: **$l.timers.set({ 'id': id, 'timeout': timeout, 'reset': reset, 'ontick': fnc, state: state })**

```js
$l.timers.set({
    'id': 'test',
    'timeout': 500,
    'reset': true,
    'ontick': function(state) { console.log('tested'); },
    'state': 5
});
```

## Removing a timer

Usage: **$l.timers.remove(_id_)**

```js
$l.timers.remove('test');
```
