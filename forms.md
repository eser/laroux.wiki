## Enabling/Disabling a form

Usage: **$l.form.toggleFormEditing(_formobj_, _value_)**

```js
var element = $l('#form');
$l.form.toggleFormEditing(element, false); // disables form
```

## Serializing a form

Usage: **$l.form.serializeFormData(_formobj_)**

```js
var element = $l('#form');
console.log($l.form.serializeFormData(element)); // returns FormData object
```

or

Usage: **$l.form.serialize(_formobj_)**

```js
var element = $l('#form');
console.log($l.form.serialize(element)); // returns { name: 'eser', surname: 'ozvataf' }
```

## Deserializing a form

Usage: **$l.form.deserialize(_formobj_, _values_)**

```js
var element = $l('#form');
$l.form.deserialize(element, { name: 'eser', surname: 'ozvataf' });
```
