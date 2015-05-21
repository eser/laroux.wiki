Available storages are *local* for localStorage, *session* for sessionStorage and *cookie* for cookies.

## Setting default cookie path

```js
$l.vars.storages.cookie.defaultPath = '/scabbia';
```

## Setting a variable

Usage: **$l.vars.set(_storage_, _name_, _value_[, _expires_, _path_])**

```js
$l.vars.set('local', 'foo', 'bar');
```

## Getting a variable

Usage: **$l.vars.get(_storage_, _name_[, _defaultValue_])**

```js
console.log($l.vars.get('local', 'foo'));
```

prints: `bar`

## Removing a variable

Usage: **$l.vars.remove(_storage_, _name_)**

```js
$l.vars.remove('local', 'foo');
```
