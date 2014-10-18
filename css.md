## Adding/removing/checking a class

```js
var target = $l('#element');

$l.css.addClass(target, 'hide');
console.log($l.css.hasClass(target, 'hide')); // returns true

$l.css.removeClass(target, 'hide');
console.log($l.css.hasClass(target, 'hide')); // returns false
```

## Toggle a class

Usage: **$l.css.toggle(_element_, _className_)**

```js
var target = $l('#element');
$l.css.toggle(target, 'hide');
```

## Setting/getting CSS attributes

```js
var target = $l('#element');

// setting property, first sample
$l.css.setProperty(target, 'text-align', 'center');

// setting property, second sample
$l.css.setProperty(target, { 'font-size': '50px', 'color': 'red' });

// getting property
console.log($l.css.getProperty(target, 'text-align')); // prints center
```

## Setting a CSS transition

Usage: **$l.css.transition(_element_, _properties_)**

```js
var target = $l('#element');

// first sample
$l.css.transition(target, { 'color': 'red' });

// second sample
$l.css.transition(
    $l('body'),
    { 'background-color': [ 'silver', '5s ease' ], 'font-size': '25px' }
);
```
