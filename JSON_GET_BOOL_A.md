### `bool JSON_GET_BOOL_A(JSON *json, int index)`

### Description

Retrieves boolean value from JSON array.

### Returns

Retrieved value.

### Example
```source.c++
for ( int i=0; i<JSON_COUNT(&json); ++i )
    OUT("<p>Married: %s</p>", JSON_GET_BOOL_A(&json, i)?"yes":"no");
```
