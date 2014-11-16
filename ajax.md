## Enabling CORS support for IE

```js
$l.ajax.corsDefault = true;
```

## Making a GET request

Usage: **$l.ajax.get(_path_, _values_, _successfnc_, _errorfnc_)**

```js
$l.ajax.get(
    '/ajax-request-url',
    null,
    function(response) {
        console.log(response);
    }
);
```

## Making a POST request

Usage: **$l.ajax.post(_path_, _values_, _postdatatype_, _successfnc_, _errorfnc_)**

```js
$l.ajax.post(
    '/ajax-request-url',
    { username: 'me', password: 'xxx', rememberme: true },
    'form',
    function(response) {
        console.log(response);
    }
);
```

## Making detailed requests

Usage: **$l.ajax.makeRequest({type: _type_, url: _url_, datatype: _datatype_, getdata: _getdata_, postdata: _postdata_, postdatatype: _postdatatype_, header: _headers_, success: _success_, error: _error_, cors: _cors_})**

```js
$l.ajax.makeRequest({
    type:         'POST',
    url:          '/ajax-request-url',
    datatype:     'json',
    postdata:     { username: 'me', password: 'xxx', rememberme: true },
    postdatatype: 'form',
    headers:      { 'X-Requested-With': 'XMLHttpRequest' },
    success:      function(response) {
                      console.log(response);
                  }
});
```
