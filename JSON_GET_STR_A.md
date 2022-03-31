### `bool JSON_GET_STR_A(JSON *json, int index, char *retval, size_t maxlen)`

### Description

Retrieves string value from JSON array. If element is of different type (i.e. integer) then string representation will be returned.

### Returns

TRUE if element has been found, otherwise FALSE.

### Example
```source.c++
for ( int i=0; i<JSON_COUNT(&json); ++i )
    OUT("<p>%d-th name: %s</p>", i, JSON_GET_STR_A(&json, i));
```
