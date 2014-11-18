## Initialization

Usage: **$l.mvc.init()**

```js
$l.ready(function() {
    $l.mvc.init();
});
```

## Basic Binding

Usage: **$l.mvc.bind(_app_, _model_[, _controller_])**

```html
<div lr-app="test">
    {{hello}}

    <span style="color: {{favoritecolor}};">{{name}}</span>
</div>
```

```js
$l.ready(function() {
    var myModel = { hello: 'hi', name: 'eser', favoritecolor: 'orange' };

    $l.mvc.init();
    $l.mvc.bind('test', myModel);
});
```

## Binding with controller

Usage: **$l.mvc.bind(_app_, _model_[, _controller_])**

```html
<div lr-app="test">
    {{hello}}

    <span style="color: {{favoritecolor}};">{{name}}</span>
</div>
```

```js
function test($model) {
    $model.name = $model.name.toUpperCase();
}

$l.ready(function() {
    var myModel = { hello: 'hi', name: 'eser', favoritecolor: 'orange' };

    $l.mvc.init();
    $l.mvc.bind('test', myModel);
});
```