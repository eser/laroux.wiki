## Setting default cookie path

```js
$l.vars.cookiePath = '/scabbia';
```

## Setting a cookie

Usage: **$l.vars.setCookie(_name_, _value_[, _expires_, _path_])**

```js
$l.vars.setCookie('foo', 'bar');
```

## Getting a cookie

Usage: **$l.vars.getCookie(_name_[, _defaultValue_, _path_])**

```js
console.log($l.vars.getCookie('foo'));
```

prints: `bar`

## Removing a cookie

Usage: **$l.vars.removeCookie(_name_[, _path_])**

```js
$l.vars.removeCookie('foo');
```

## Setting an object to local storage

Usage: **$l.vars.setLocal(_name_, _value_)**

```js
$l.vars.setLocal('foo', { bar: true });
```

## Getting an object from local storage

Usage: **$l.vars.getLocal(_name_[, _defaultValue_])**

```js
console.log($l.vars.getLocal('foo'));
```

prints: `{bar: true}`

## Removing an object from local storage

Usage: **$l.vars.removeLocal(_name_)**

```js
$l.vars.removeLocal('foo');
```

## Setting an object to session storage

Usage: **$l.vars.setSession(_name_, _value_)**

```js
$l.vars.setSession('foo', { bar: true });
```

## Getting an object from session storage

Usage: **$l.vars.getSession(_name_[, _defaultValue_])**

```js
console.log($l.vars.getSession('foo'));
```

prints: `{bar: true}`

## Removing an object from session storage

Usage: **$l.vars.removeSession(_name_)**

```js
$l.vars.removeSession('foo');
```