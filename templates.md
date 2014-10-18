Templates is a container which consists of external template engine such as Hogan, Mustache, Handlebars, etc. It simply behaves as a proxy that enhances inner template engine with some helper methods.


## Setting the template engine

Usage: **$l.templates = _object_;**

```js
$l.templates.engine = Hogan;
```

## Loading a template from DOM element

Usage: **$l.templates.load(_element_[, _options_])**

```js
// let's say it's: Hello {{name}}
var source = $l('#template-source');

var template = $l.templates.load(source);
console.log(template.render({ 'name': 'Eser' });
```

reads `#template-source`'s contents and returns the object created by template engine,
by calling its render method, console prints: `Hello Eser`

## Rendering a template from DOM element

Usage: **$l.templates.apply(_element_, _model_[, _options_])**

```js
// let's say it's: Hello {{name}}
var source = $l('#template-source');

console.log($l.templates.apply(source, { 'name': 'Eser' }));
```

reads `#template-source`'s contents, applies model on template, returns generated content,
then prints: `Hello Eser`


## Rendering a template into DOM tree

Usage: **$l.templates.insert(_element_, _model_, _target_[, _position_, _options_])**

```js
// let's say it's: Hello {{name}}
var source = $l('#template-source');
var target = $l('#renderbox');

$l.templates.insert(source, { 'name': 'Eser' }, target);
```

reads `#template-source`'s contents, applies model on template, then appends generated content to `#renderbox` element.