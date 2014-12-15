## Make a form asynchronous

Usage: **$l.form.ajaxForm(_formobj_[, _fncfinish_, _fncbegin_])**

```js
var element = $l('#form');
$l.form.ajaxForm(element);
```

## Enabling/Disabling a form

Usage: **$l.form.toggleFormEditing(_formobj_[, _value_])**

```js
var element = $l('#form');
$l.form.toggleFormEditing(element, false); // disables form
```

## Serializing a form

Usage: **$l.form.serializeFormData(_formobj_)**

```js
var element = $l('#form');
// returns FormData object
console.log($l.form.serializeFormData(element));
```

or

Usage: **$l.form.serialize(_formobj_)**

```js
var element = $l('#form');
// returns { name: 'eser', surname: 'ozvataf' }
console.log($l.form.serialize(element));
```

## Deserializing a form

Usage: **$l.form.deserialize(_formobj_, _values_)**

```js
var element = $l('#form');
$l.form.deserialize(element, { name: 'eser', surname: 'ozvataf' });
```
