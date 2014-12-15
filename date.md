## Human-readable time span

Usage: **$l.date.parseEpoch(_timespan_[, _limitWithWeeks_])**

```js
// returns '5 seconds'
console.log($l.date.parseEpoch(5000));
```

## Short Date

Usage: **$l.date.getShortDateString(_date_[, _includeTime_])**

```js
// returns 'now'
console.log($l.date.getShortDateString(new Date()));
```

```js
var yesterday = new Date();
yesterday.setDate(yesterday.getDate() - 1);

// returns 'a day'
console.log($l.date.getShortDateString(yesterday));
```

```js
var someday = new Date(2010, 1, 1, 0, 0);
// returns '01.02.2010'
console.log($l.date.getShortDateString(someday));
// returns '01.02.2010 00:00'
console.log($l.date.getShortDateString(someday, true));
```

## Long Date

Usage: **$l.date.getLongDateString(_date_[, _includeTime_])**

```js
var now = new Date(); 
// returns '17 November 2014'
console.log($l.date.getLongDateString(now));
// returns '17 November 2014 01:47'
console.log($l.date.getLongDateString(now, true));
```

## Custom Date

Usage: **$l.date.getCustomDateString(_format_, _date_)**

```js
console.log($l.date.getCustomDateString('dd/MM/yyyy HH:ss', new Date()));
// returns '17/11/2014 01:47'
```