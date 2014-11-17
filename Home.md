# laroux.js

## Demos
See [GitHub Page](https://larukedi.github.io/laroux.js/) for feature demonstrations.

## Components
* [Ajax](ajax)
* [Anim](anim)
* [CSS](css)
* [Date](date)
* [DOM](dom)
* [Events](events)
* [Forms](forms)
* [Helpers](helpers)
* [MVC](mvc)
* [Stack](stack)
* [Templates](templates)
* [Timers](timers)
* [Triggers](triggers)
* [UI](ui)
* [Vars](vars)

## Sample Usage

```js

$l.ready(function() {
    var buttons = $l(['.confirm-action']);

    $l.css.setProperty(buttons, 'background-color', 'crimson');
    $l.dom.setEvent(
        buttons,
        'click',
        function(event, element) {
            if (!confirm('Are you sure to do it?')) {
                return false; // cancel event
            }
        }
    );
});

```


## Extension Sample

```js

$l.extend({

    'test': function() { console.log('tested') }

});

console.log($l.test());

```

prints `tested`

## Each

```js

$l.each(
    {a: 1, b: 2},
    function(i, item) { console.log(i + ' -> ' + item); }
);

```

prints
```
a -> 1
b -> 2
```

## Map

```js

$l.map(
    {a: 1, b: 2},
    function(i, item) { console.log(i + ' -> ' + item); }
);

```

prints
```
a -> 1
b -> 2
```