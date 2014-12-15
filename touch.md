## Subscribing to a touch event

Usage: **$l.dom.setEvent(_element_, _eventName_, _fnc_)**

```js
var movingObject = $l.id('moving-object');

$l.dom.setEvent(
    movingObject,
    'tap',
    function(event) {
        console.log('tap', event);
    }
);

$l.dom.setEvent(
    movingObject,
    'dbltap',
    function(event) {
        console.log('dbltap', event);
    }
);

$l.dom.setEvent(
    movingObject,
    'longtap',
    function(event) {
        console.log('longtap', event);
    }
);
```