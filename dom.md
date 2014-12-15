## Getting an element by its id

Usage: **$l.id(_elementId_[, _parent_])**

```js
var myDiv = $l.id('my-div');
console.log(myDiv);
```

prints: `<div id=​"my-div"></div>`

## Getting an element by its id (cached)

Usage: **$l.idc(_elementId_)**

```js
var myDiv = $l.idc('my-div');
console.log(myDiv);
```

prints: `<div id=​"my-div"></div>`

## Getting an element

Usage: **$l(_selector_[, _parent_])**

```js
var textUsername = $l('#username');
console.log(textUsername);
```

prints: `<input id=​"username" class="inp" type="text" name="username" />`

## Getting array of elements

Usage: **$l(_selector_[, _parent_])**

Note: _selector_ argument must be an array

```js
var textboxes = $l(['.inp']);
console.log(textboxes);
```

prints: `[ <input id=​"username" class="inp" type="text" name="username" />, <input id=​"password" class="inp" type="password" name="password" /> ]`

## Getting array of elements by their class

Usage: **$l.dom.selectByClass(_selector_[, _parent_])**

```js
var textboxes = $l.dom.selectByClass('inp');
console.log(textboxes);
```

prints: `[ <input id=​"username" class="inp" type="text" name="username" />, <input id=​"password" class="inp" type="password" name="password" /> ]`

## Checks classes of document element

Usage: **$l.dom.docprop(_classname_)**

```js
// if document's root element is <html class="js no-touch localstorage">
if ($l.dom.docprop('localstorage')) {
   localStorage.setItem('test', 'testvalue');
}
```

## Setting/getting element attributes

Usage: **$l.dom.attr(_element_, _attribute_[, _value_])**

```js
var target = $l.id('element');

// setting attribute
$l.dom.attr(target, 'id', 'new-id');

// getting attribute
console.log($l.dom.attr(target, 'id')); // prints new-id
```

## Setting/getting element data

Usage: **$l.dom.data(_element_, _key_[, _value_])**

```js
var target = $l.id('element');

// setting data (data-tag attribute on the element)
$l.dom.data(target, 'tag', 'improvement');

// getting data
console.log($l.dom.data(target, 'tag')); // prints improvement
```

## Setting DOM events

Usage: **$l.dom.setEvent(_element_, _eventname_, _fnc_)**

```js
$l.dom.setEvent(
    $l('#btn-submit'), // single element
    'click',
    function(event, element) {
        console.log(event);
        return false; // override event
    }
);

$l.dom.setEvent(
    $l(['.confirm-action']), // array of elements
    'click',
    function(event, element) {
        if (!confirm('Are you sure to do it?')) {
            return false; // cancel event
        }
    }
);
```

## Creating new elements with HTML

Usage: **$l.dom.create(_html_)**

```js
var fragment = $l.dom.create(
    '<div class="test"><strong>bold</strong> content</div>'
);
document.body.insertBefore(fragment, document.body.firstChild);
```

or

Usage: **$l.dom.insert(_element_, _position_, _content_)**

```js
$l.dom.insert(
    document.body.firstChild,
    'beforeBegin', // beforeEnd, afterBegin, afterEnd
    '<div class="test"><strong>bold</strong> content</div>'
);
```

## Creating new elements with parameters

Usage: **$l.dom.createElement(_element_, _attributes_, _children_)**

```js
var element = $l.dom.createElement(
    'DIV',
    { 'class': 'pull-right' },
    'test'
);
$l('body').appendChild(element);
```

## Various Methods

```js
var target = $l('#content');

// clear all children and content inside the target
$l.dom.clear(target);

// insert new content
$l.dom.append(target, '<em>second</em>');
$l.dom.prepend(target, 'first');

// replace created content
$l.dom.replace(target, '<div>fresh start</div>');

// clone first child
$l.dom.clone(target.firstChild, $l.dom.cloneAppend);
```