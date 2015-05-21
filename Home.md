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
* [Deferred](deferred)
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
* [Vars](vars)
* [When](when)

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
