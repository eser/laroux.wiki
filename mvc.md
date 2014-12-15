## Basic Binding

Usage: **$l.mvc.init(_app_, _model_)**

```html
<div id="test">
    <span lr-bind="prop.textContent: hello"></span>
    <span lr-bind="style.color: favoritecolor, prop.textContent: name"></span>
</div>
```

```js
$l.ready(function() {
    var myModel = new $l.stack({
        hello: 'hi',
        name: 'eser',
        favoritecolor: 'orange'
    });
    $l.mvc.init('test', myModel);
});
```