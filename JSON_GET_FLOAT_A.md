### `bool JSON_GET_FLOAT_A(JSON *json, int index, float *retval)`

### Description

Retrieves float value from JSON array.

### Returns

TRUE if element has been found, otherwise FALSE.

### Example
```source.c++
for ( int i=0; i<JSON_COUNT(&json); ++i )
    OUT("<p>%d-th balance: %.2f</p>", i, JSON_GET_FLOAT_A(&json, i));
```
