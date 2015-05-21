## Each

Usage: **$l.each(_obj_, function(_key_, _value_)[, _testOwnProperties_])**

Alternative: **$l.aeach** for objects with 'length' property

```js

$l.each(
    {a: 1, b: 2},
    function(i, item) { console.log(i + ' -> ' + item); }
);

```

prints
```
a -> 1
b -> 2
```

## Map

Usage: **$l.map(_obj_, function(_value_, _key_)[, _dontSkipReturns_, _testOwnProperties_])**

Alternative: **$l.amap** for objects with 'length' property

```js

$l.map(
    {a: 1, b: 2, c: 3},
    function(item, i) { if (item >= 2) { return i; } }
);

```

returns `["b", "c"]`

## Index

Usage: **$l.index(_obj_, _value_[, _testOwnProperties_])**

Alternative: **$l.aindex** for objects with 'length' property

```js

$l.index(
    {a: 1, b: 2, c: 3},
    2
);

```

returns `"b"`

## Extending objects

Usage: **$l.extend(_obj1_, _obj2_)**

```js
// prints '{id: 1, name: 'eser', count: 5}'
console.log($l.extend({id: 1}, {name: 'eser', count: 5}));
```

## Extending objects with namespaces

Usage: **$l.extendNs(_obj1_, _namespace_, _obj2_)**

```js
// prints '{id: 1, name: 'eser', count: 5}'
$l.extendNs($l, 'plugins.test', {id: 1, name: 'eser', count: 5})
console.log($l.plugins.test);
```

## Gets an unique id

Usage: **$l.getUniqueId()**

```js
console.log($l.getUniqueId()); // prints 'uid-1'
console.log($l.getUniqueId()); // prints 'uid-2'
```

## Generating query string

Usage: **$l.buildQueryString(_values_[, _rfc3986_])**

```js
var element = $l('#form');
var serialized = $l.form.serialize(element);

// prints name=eser&surname=ozvataf&title=software%20designer
console.log($l.buildQueryString(serialized));
```

## Generating FormData object

Usage: **$l.buildFormData(_values_)**

```js
var element = $l('#form');
var serialized = $l.form.serialize(element);

serialized.remember = '1';
// prints FormData object
console.log($l.buildFormData(serialized));
```

## Formatting a string

Usage: **$l.format(_format_, _arguments_...)**

```js
var username = 'eser';
// prints 'name: eser'
console.log($l.format('name: %s', username));
```

## Replacing all matches

Usage: **$l.replaceAll(_text_, _dictionary_)**

```js
var dict = {'e': 'ii', 'a': 'o'};
// prints 'loroux.js hiilpiirs'
console.log($l.replaceAll('laroux.js helpers', dict));
```

## Transform string into camel case

Usage: **$l.camelCase(_value_)**

```js
// prints 'textAlign'
console.log($l.camelCase('text-align'));
```

## Transform string back from camel case

Usage: **$l.antiCamelCase(_value_)**

```js
// prints 'text-align'
console.log($l.antiCamelCase('textAlign'));
```

## Encoding special characters

Usage: **$l.quoteAttr(_value_)**

```js
// prints '&lt;br clear=&quot;all&quot; /&gt;'
console.log($l.quoteAttr('<br clear="all" />'));
```

## Generating random value

Usage: **$l.random(_min_, _max_)**

```js
// prints a random number between 1 and 5
console.log($l.random(1, 5));
```

## Getting values from a single column

Usage: **$l.column(_obj_, _key_)**

```js
var arr = [{id: 1, count: 5}, {id: 2, count: 12}];
// prints '[5, 12]'
console.log($l.column(arr, 'count'));
```

## Shuffling array values

Usage: **$l.shuffle(_obj_)**

```js
var arr = [1, 2, 3, 4, 5];
// prints '[3, 1, 2, 5, 4]'
console.log($l.shuffle(arr));
```

## Duplicating an object

Usage: **$l.duplicate(_obj_)**

```js
// prints '[5]'
console.log($l.duplicate([5]));
```

## Getting count of elements

Usage: **$l.getLength(_obj_)**

```js
// prints '3'
console.log($l.getLength({id: 1, name: 'eser', count: 5}));
```

## Getting elements with dot notation

Usage: **$l.getElement(_obj_, _key_[, _defaultValue_, _delimiter_])**

```js
// prints '1'
console.log($l.getElement({id: 1, child: { a: 1 }}, 'child.a'));
```

## Getting keys for dot notation

Usage: **$l.getKeysRecursive(_obj_[, _delimiter_, _prefix_, _keys_])**

```js
// prints '["id", "child", "child.a", "child.b"]'
console.log($l.getKeysRecursive({id: 1, child: { a: 1, b: 2 }}));
```