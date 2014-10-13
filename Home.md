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
* [UI](ui)

## Undocumented Components
* [MVC](mvc)
* [Storage](storage)
* [Templates](templates)
* [Triggers](triggers)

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