## Converts a keyname to keycode

Usage: **$l.keys.keyName(_keyname_)**

```js
console.log($l.keys.keyName(13));
// returns 'enter'
```

## Assigns a hotkey

Usage: **$l.keys.assign({target: _target_, key: _key_, shift: _shift_, ctrl: _ctrl_, alt: _alt_, disableInputs: _disableInputs_, fnc: _fnc_})**

```js
$l.keys.assign({
    target: document,
    key: 'f7',
    fnc: function() { alert('pressed.'); }
});
```
