## Making a GET request

Usage: **$l.ajax.get(_path_, _values_, _successfnc_, _errorfnc_)**

```js
$l.ajax.get(
    '/ajax-request-url',
    {},
    function(response) {
        console.log(response);
    }
);
```

## Making detailed requests

Usage: **$l.ajax.makeRequest({type: _type_, url: _url_, getdata: _getdata_, postdata: _postdata_, datatype: _datatype_, header: _headers_, success: _success_, error: _error_})**

```js
$l.ajax.makeRequest({
    type:     'POST',
    url:      '/ajax-request-url',
    postdata: {},
    datatype: 'json',
    headers:  { 'X-Requested-With': 'XMLHttpRequest' },
    success:  function(response) {
                  console.log(response);
              }
});
```
