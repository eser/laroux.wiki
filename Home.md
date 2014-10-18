# laroux.js

## Components
* [Ajax](ajax)
* [Cookies](cookies)
* [CSS](css)
* [Date](date)
* [DOM](dom)
* [Events](events)
* [Forms](forms)
* [Helpers](helpers)
* [Stack](stack)
* [Triggers](triggers)
* [UI](ui)

## Undocumented Components
* [Templates](templates)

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