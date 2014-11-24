## Setting a wrapper shortcut

```js
// for $('body')
window.$ = $l.wrapper;
```

## Creating a wrapper object

Usage: **$l.wrapper(_selector_)**

```js
$l.wrapper('body')
```

## Chain methods with wrapper object

Usage: **$l.wrapper(_selector_).method().other().another()**

```js
console.log($l.wrapper('body').addClass('test').hasClass('test'));
```

prints `true`
