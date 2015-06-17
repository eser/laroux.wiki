## Observable

Observable is a simple collection object allows basic operations for model based data in mvc/mvvm scenarios.


### Constructing an observable object

Usage: **new $l.types.observable()**

```js
var model = new $l.types.observable();
model.set('id', 1);
model.setRange({count: 15, name: 'eser'});

// prints '["id", "count", "name"]'
console.log(model.keys());
```

### Getting an object from model

Usage: **model.get(_key_[, _defaultValue_])**

```js
// prints 'eser'
console.log(model.get('name'));
```

### Getting a bunch of objects from model

Usage: **model.getRange(_keys_)**

```js
// prints '{count: 15, name: "eser"}'
console.log(model.getRange(['name', 'count']));
```

### Getting length of model

Usage: **model.length()**

```js
// prints '3'
console.log(model.length());
```

### Checking if model has a key

Usage: **model.exists(_key_)**

```js
// prints 'true'
console.log(model.exists('name'));
```

### Removing an object from model

Usage: **model.remove(_key_)**

```js
model.remove('name');
```

### Removing all objects from model

Usage: **model.clear()**

```js
model.clear();
```
