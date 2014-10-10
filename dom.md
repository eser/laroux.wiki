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
var textboxes = $l(['.input']);
console.log(textboxes);
```

prints: `[ <input id=​"username" class="input" type="text" name="username" />, <input id=​"password" class="input" type="password" name="password" /> ]`