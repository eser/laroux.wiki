# laroux.js

## Components
* [Ajax](ajax)
* [Anim](anim)
* [Cookies](cookies)
* [CSS](css)
* [Date](date)
* [DOM](dom)
* [Events](events)
* [Forms](forms)
* [Helpers](helpers)
* [Stack](stack)
* [Templates](templates)
* [Timers](timers)
* [Triggers](triggers)
* [UI](ui)

## Incomplete Components
* MVC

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