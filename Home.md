[![laroux.js logo](https://larukedi.github.io/laroux.js/assets/images/logo-medium.png)](https://larukedi.github.io/laroux.js/)

## Guides

- **Basic documentation** (you're here)
- [Feature demonstrations](https://larukedi.github.io/laroux.js/)
- [Frequently asked questions](https://larukedi.github.io/laroux.js/faq.html)
- [Code snippets](https://larukedi.github.io/laroux.js/snippets.html)
- [Benchmark results](https://larukedi.github.io/laroux.js/benchmarks.html)
- [Releases and changelogs](https://github.com/larukedi/laroux.js/releases)

## Components
* [Ajax](ajax)
* [Anim](anim)
* [CSS](css)
* [Date](date)
* [DOM](dom)
* [Events](events)
* [Forms](forms)
* [Helpers](helpers)
* [Keys](keys)
* [MVC](mvc)
* [Stack](stack)
* [Templates](templates)
* [Timers](timers)
* [Touch](touch)
* [Triggers](triggers)
* [UI](ui)
* [Vars](vars)
* [Wrapper](wrapper)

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

    'test': function() { console.log('tested'); }

});

$l.test();

```

prints `tested`

## Each

Usage: **$l.each(_obj_, function(_key_, _value_) { ... })**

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

Usage: **$l.map(_obj_, function(_value_, _key_) { ... })**

```js

$l.map(
    {a: 1, b: 2, c: 3},
    function(item, i) { if (item >= 2) { return i; } }
);

```

returns `["b", "c"]`
