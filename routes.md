Routes handles hash-based routing on browser.

### Adding a route

Usage: **$l.routes.add(_path_, _callback_)**

```js
$l.routes.add('users/:name', function (name) {
  console.log(name);
});
```

### Navigation to a route

Usage: **$l.routes.go(_path_)**

```js
$l.routes.go('users/eserozvataf');
```

### Adding a named route

Usage: **$l.routes.addNamed(_name_, _path_, _callback_)**

```js
$l.routes.addNamed('user', 'users/:name', function (name) {
  console.log(name);
});
```

### Navigation to a named route

Usage: **$l.routes.goNamed(_name_, _params_)**

```js
$l.routes.goNamed('user', { name: 'eserozvataf' });
```