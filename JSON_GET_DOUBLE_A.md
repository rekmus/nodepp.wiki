### `double JSON_GET_DOUBLE_A(JSON *json, int index)`

### Description

Retrieves double value from JSON array.

### Returns

Retrieved value.

### Example
```source.c++
for ( int i=0; i<JSON_COUNT(&json); ++i )
    OUT("<p>%d-th balance: %.2lf</p>", i, JSON_GET_DOUBLE_A(&json, i));
```
