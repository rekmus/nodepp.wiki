### `bool REQ_COOKIE(const char *name, char *value)`

### Description

Retrieves cookie value. *value* can be up to NPP_MAX_VALUE_LEN + '0' length.

### Returns

Returns *true* if cookie with *name* is present in the request, otherwise *false*.

### Example
```source.c++
char sess_data[NPP_MAX_VALUE_LEN+1];

if ( REQ_COOKIE("sess_data", sess_data) )
    // use sess_data
```
