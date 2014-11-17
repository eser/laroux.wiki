## Setting a timer

Usage: **$l.timers.set({ id: _id_, timeout: _timeout_, reset: _reset_, ontick: _fnc_, state: _state_ })**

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
