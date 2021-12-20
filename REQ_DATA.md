### `char *REQ_DATA`

### Description

Request payload.

### Returns

Returns NULL-terminated string containing request payload.

### Example
```source.c++
JSON req={0};

if ( !JSON_FROM_STRING(&req, REQ_DATA) )
    return ERR_INVALID_REQUEST;
```
