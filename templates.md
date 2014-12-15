Templates is a container which consists of external template engine such as Hogan, Mustache, Handlebars, etc. It simply behaves as a proxy that enhances inner template engine with some helper methods.


## Setting the template engine

Usage: **$l.templates.engine = _engineName_;**

```js
// available options: plain, hogan, mustache, handlebars, lodash and underscore.
$l.templates.engine = 'hogan';
```

## Loading a template from DOM element

Usage: **$l.templates.apply(_element_, _model_[, _options_])**

```js
// let's say it's: Hello {{name}}
var source = $l.id('template-source');
var template = $l.templates.apply(source, { 'name': 'Eser' });
console.log(template);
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