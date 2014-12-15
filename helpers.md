## Gets an unique id

Usage: **$l.helpers.getUniqueId()**

```js
console.log($l.helpers.getUniqueId()); // prints 'uid-1'
console.log($l.helpers.getUniqueId()); // prints 'uid-2'
```

## Generating query string

Usage: **$l.helpers.buildQueryString(_values_[, _rfc3986_])**

```js
var element = $l('#form');
var serialized = $l.form.serialize(element);

// prints name=eser&surname=ozvataf&title=software%20designer
console.log($l.helpers.buildQueryString(serialized));
```

## Generating FormData object

Usage: **$l.helpers.buildFormData(_values_)**

```js
var element = $l('#form');
var serialized = $l.form.serialize(element);

serialized.remember = '1';
// prints FormData object
console.log($l.helpers.buildFormData(serialized));
```

## Formatting a string

Usage: **$l.helpers.format(_format_, _arguments_...)**

```js
var username = 'eser';
// prints 'name: eser'
console.log($l.helpers.format('name: %s', username));
```

## Replacing all matches

Usage: **$l.helpers.replaceAll(_text_, _dictionary_)**

```js
var dict = {'e': 'ii', 'a': 'o'};
// prints 'loroux.js hiilpiirs'
console.log($l.helpers.replaceAll('laroux.js helpers', dict));
```

## Transform string into camel case

Usage: **$l.helpers.camelCase(_value_)**

```js
// prints 'textAlign'
console.log($l.helpers.camelCase('text-align'));
```

## Transform string back from camel case

Usage: **$l.helpers.antiCamelCase(_value_)**

```js
// prints 'text-align'
console.log($l.helpers.antiCamelCase('textAlign'));
```

## Encoding special characters

Usage: **$l.helpers.quoteAttr(_value_)**

```js
// prints '&lt;br clear=&quot;all&quot; /&gt;'
console.log($l.helpers.quoteAttr('<br clear="all" />'));
```

## Generating random value

Usage: **$l.helpers.random(_min_, _max_)**

```js
// prints a random number between 1 and 5
console.log($l.helpers.random(1, 5));
```

## Getting values from a single column

Usage: **$l.helpers.column(_obj_, _key_)**

```js
var arr = [{id: 1, count: 5}, {id: 2, count: 12}];
// prints '[5, 12]'
console.log($l.helpers.column(arr, 'count'));
```

## Shuffling array values

Usage: **$l.helpers.shuffle(_obj_)**

```js
var arr = [1, 2, 3, 4, 5];
// prints '[3, 1, 2, 5, 4]'
console.log($l.helpers.shuffle(arr));
```

## Merging arrays

Usage: **$l.helpers.merge(_obj1_, _arguments_...)**

```js
// prints '{id: 1, name: 'eser', count: 5}'
console.log($l.helpers.merge({id: 1}, {name: 'eser', count: 5}));
```

## Duplicating an object

Usage: **$l.helpers.duplicate(_obj_)**

```js
// prints '[5]'
console.log($l.helpers.duplicate([5]));
```

## Getting count of elements

Usage: **$l.helpers.getLength(_obj_)**

```js
// prints '3'
console.log($l.helpers.getLength({id: 1, name: 'eser', count: 5}));
```

## Getting elements with dot notation

Usage: **$l.helpers.getElement(_obj_, _key_[, _defaultValue_, _delimiter_])**

```js
// prints '1'
console.log($l.helpers.getElement({id: 1, child: { a: 1 }}, 'child.a'));
```

## Getting keys for dot notation

Usage: **$l.helpers.getKeysRecursive(_obj_[, _delimiter_, _prefix_, _keys_])**

```js
// prints '["id", "child", "child.a", "child.b"]'
console.log($l.helpers.getKeysRecursive({id: 1, child: { a: 1, b: 2 }}));
```