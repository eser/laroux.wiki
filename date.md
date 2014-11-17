## Human-readable time span

Usage: **$l.date.parseEpoch(_timespan_[, _limitWithWeeks_])**

```js
console.log($l.date.parseEpoch(5000)); // returns '5 seconds'
```

## Short Date

Usage: **$l.date.getDateString(_date_[, _monthNames_])**

```js
console.log($l.date.getDateString(new Date())); // returns 'now'
```

```js
var yesterday = new Date();
yesterday.setDate(yesterday.getDate() - 1);

console.log($l.date.getDateString(yesterday)); // returns 'a day'
```

```js
var someday = new Date(2010, 1, 1, 0, 0);
console.log($l.date.getDateString(someday)); // returns '01.02.2010'
console.log($l.date.getDateString(someday, true)); // returns '01 Feb 2010'
```

## Long Date

Usage: **$l.date.getLongDateString(_date_[, _monthNames_, _includeTime_])**

```js
var now = new Date(); 
console.log($l.date.getLongDateString(now)); // returns '17.11.2014'
console.log($l.date.getLongDateString(now, true)); // returns '17 Nov 2014'
console.log($l.date.getLongDateString(now, true, true)); // returns '17 Nov 2014 01:47'
```
