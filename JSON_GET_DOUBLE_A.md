### `bool JSON_GET_DOUBLE_A(JSON *json, int index, double *retval)`

### Description

Retrieves double value from JSON array.

### Returns

TRUE if element has been found, otherwise FALSE.

### Example
```source.c++
for ( int i=0; i<JSON_COUNT(&json); ++i )
    OUT("<p>%d-th balance: %.2lf</p>", i, JSON_GET_DOUBLE_A(&json, i));
```
