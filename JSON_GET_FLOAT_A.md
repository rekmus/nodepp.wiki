### `double JSON_GET_FLOAT_A(JSON *json, int index)`

### Description

Retrieves float value from JSON array.

### Returns

Retrieved value.

### Example
```source.c++
for ( int i=0; i<JSON_COUNT(&json); ++i )
    OUT("<p>%d-th balance: %.2f</p>", i, JSON_GET_FLOAT_A(&json, i));
```
