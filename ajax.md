## Enabling CORS support for IE

```js
$l.ajax.corsDefault = true;
```

## Making a GET request

Usage: **$l.ajax.get(_path_[, _values_, _cors_])**

```js
// url: /listUsers 
$l.ajax.get('/listUsers').done(
    function(response) {
        console.log(response);
    }
);
```

```js
// url: /getUser?userId=5&allDetails=true
$l.ajax.get(
    '/getUser',
    { userId: 5, allDetails: true }
).done(
    function(response) {
        console.log(response);
    }
);
```

## Making a GET request with JSON response

Usage: **$l.ajax.getJson(_path_[, _values_, _cors_])**

```js
// url: /listUsers 
$l.ajax.getJson('/listUsers').done(
    function(response) {
        console.log(response);
    }
);
```

## Making a POST request

Usage: **$l.ajax.post(_path_[, _values_, _cors_])**

```js
$l.ajax.post(
    '/login',
    { username: 'me', password: 'xxx', rememberme: true }
).done(
    function(response) {
        console.log(response);
    }
);
```

## Making a POST request with FormData

Usage: **$l.ajax.post(_path_[, _values_, _cors_])**

```js
var formData = new FormData();
formData.append('fullname', 'Laroux Blackmore');
formData.append('profilepicture', fileInputElement.files[0]);

$l.ajax.post('/updateProfile', formData).done(
    function(response) {
        console.log(response);
    }
);
```

## Making a POST request with JSON request/responses

Usage: **$l.ajax.postJson(_path_[, _values_, _cors_])**

```js
$l.ajax.postJson(
    '/login',
    { username: 'me', password: 'xxx', rememberme: true }
).done(
    function(response) {
        console.log(response);
    }
);
```

## Executing a Remote Script

Usage: **$l.ajax.getScript(_path_[, _values_, _cors_])**

```js
$l.ajax.getScript(
    'http://www.foo.com/bar.js'
);
```

## JSONP

Usage: **$l.ajax.getJsonP(_path_, _values_, _method_[, _cors_])**

```js
function getMemberData(data) {
    console.log(data);
}

$l.ajax.getJsonP(
    'http://www.foo.com/bar.jsonp',
    { memberId: 5 },
    'getMemberData'
);
```

## Making detailed requests

Usage: **$l.ajax.makeRequest({type: _type_, url: _url_, datatype: _datatype_, getdata: _getdata_, postdata: _postdata_, postdatatype: _postdatatype_, header: _headers_, cors: _cors_, jsonp: _jsonp_})**

```js
$l.ajax.makeRequest({
    type:         'POST',
    url:          '/ajax-request-url',
    datatype:     'json',
    postdata:     { username: 'me', password: 'xxx', rememberme: true },
    postdatatype: 'form',
    cors:         true,
    headers:      { 'X-Requested-With': 'XMLHttpRequest' }
}).done(
    function(response) {
        console.log('success', response);
    }
).fail(
    function(err) {
        console.log('failed', err);
    }
);
```