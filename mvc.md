## Basic Binding

```html
<div lr-app="test">
    {{hello}}

    <span style="color: {{favoritecolor}};">{{name}}</span>
</div>
```

```js
$l.ready(function() {
    var myModel = { hello: 'hi', name: 'eser', favoritecolor: 'darkorange' };

    $l.mvc.init();
    $l.mvc.bind('test', myModel);
});
```

## Binding with controller

```html
<div lr-app="test">
    {{hello}}

    <span style="color: {{favoritecolor}};">{{name}}</span>
</div>
```

```js
function deneme($scope) {
    $scope.name = $scope.name.toUpperCase();
}

$l.ready(function() {
    var myModel = { hello: 'hi', name: 'eser', favoritecolor: 'darkorange' };

    $l.mvc.init();
    $l.mvc.bind('test', myModel);
});
```