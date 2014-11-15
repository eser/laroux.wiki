## Creating an animation

Usage: **$l.anim.set({object: _object_, property: _property_, from: _from_, to: _to_, time: _time_, unit: _unit_, reset: _reset_})**

```js
$l.anim.set({
    object:   document.body,
    property: 'scrollTop',
    from:     null, // current position
    to:       250,
    time:     800,
    unit:     null, // no units
    reset:    false
});
```

## Creating a CSS animation

Usage: **$l.anim.setCss({object: _object_, property: _property_, from: _from_, to: _to_, time: _time_, unit: _unit_, reset: _reset_})**

```js
$l.anim.setCss({
    object:   animObj,
    property: 'font-size',
    from:     null, // current value
    to:       30,
    time:     1200,
    unit:     'pt',
    reset:    true
});
```
