Stack is a simple collection object allows basic add/remove operations for key-value based data.


## Constructing a stack object

Usage: **new $l.stack()**

```js
var stack = new $l.stack();
stack.add('id', 1);
stack.addRange({count: 15, name: 'eser'});

// prints '["id", "count", "name"]'
console.log(stack.keys());
```

## Getting an object from stack

Usage: **stack.get(_key_[, _defaultValue_])**

```js
// prints 'eser'
console.log(stack.get('name'));
```

## Getting a bunch of objects from stack

Usage: **stack.getRange(_keys_)**

```js
// prints '{count: 15, name: "eser"}'
console.log(stack.getRange(['name', 'count']));
```

## Getting length of stack

Usage: **stack.length()**

```js
// prints '3'
console.log(stack.length());
```

## Checking if stack has a key

Usage: **stack.exists(_key_)**

```js
// prints 'true'
console.log(stack.exists('name'));
```

## Removing an object from stack

Usage: **stack.remove(_key_)**

```js
stack.remove('name');
```

## Removing all objects from stack

Usage: **stack.clear()**

```js
stack.clear();
```
