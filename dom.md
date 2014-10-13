# DOM

## Getting an element

Usage: **$l(_selector_)**

```js
var textUsername = $l('#username');
console.log(textUsername);
```

prints: `<input id=​"username" class="input" type="text" name="username" />`

## Getting array of elements

Usage: **$l([_selector_])**

```js
var textboxes = $l(['.inp']);
console.log(textboxes);
```

prints: `[ <input id=​"username" class="inp" type="text" name="username" />, <input id=​"password" class="inp" type="password" name="password" /> ]`

## Getting array of elements by their class

Usage: **$l.dom.selectByClass([_selector_])**

```js
var textboxes = $l.dom.selectByClass('inp');
console.log(textboxes);
```

prints: `[ <input id=​"username" class="inp" type="text" name="username" />, <input id=​"password" class="inp" type="password" name="password" /> ]`

## Checks <html> classes

Usage: **$l.dom.docprop(_classname_)**

```js
// if document's root element is <html class="js no-touch localstorage">
if ($l.dom.docprop('localstorage')) {
   localStorage.setItem('test', 'testvalue');
}
```

## Setting DOM events

Usage: **$l.dom.setEvent(_element_, _eventname_, _fnc_)**

```js
$l.dom.setEvent(
    $l('#btn-submit'),
    'click',
    function(event, element) {
        console.log(event);
        return false;
    }
);
```