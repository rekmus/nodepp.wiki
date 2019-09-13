### `bool QSI(const char *param, int *value)`

### Description

Scans query string for *param* and if found, converts it to int and copies to *value*. For POST, PUT and DELETE methods it assumes query string is in payload.

### Returns

Returns *true* if param is present in query string, otherwise *false*.

### Example
```source.c++
int page;

if ( !QSI("page", &page) )
    page = 1;
```
