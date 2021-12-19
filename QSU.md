### `bool QSU(const char *param, unsigned *value)`

### Description

Scans query string for *param* and if found, converts it to unsigned int and copies to *value*. For POST, PUT and DELETE methods it assumes query string is in payload.

### Returns

Returns *true* if param is present in query string, otherwise *false*.

### Example
```source.c++
unsigned counter;

if ( !QSU("counter", &counter) )
    counter = 0;
```
