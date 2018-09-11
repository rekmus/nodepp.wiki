### `long JSON_GET_INT_A(JSON json, int index)`

### Description

Retrieves (long) integer value from JSON array.

### Returns

Retrieved value.

### Example
```source.c++
for ( int i=0; i<JSON_COUNT(json); ++i )
    OUT("<p>%d-th value: %d</p>", i, JSON_GET_INT_A(json, i));
```
