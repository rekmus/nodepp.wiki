### `void CALL_HTTP_DISCONNECT`

### Description

Closes connection open with [CALL_HTTP](https://github.com/rekmus/nodepp/wiki/CALL_HTTP).

### Returns

None

### Example
```source.c++
while ( !all_sent )
{
    CALL_HTTP(data, NULL, "POST", url, true);
    // error handling omitted
}

CALL_HTTP_DISCONNECT;
```
