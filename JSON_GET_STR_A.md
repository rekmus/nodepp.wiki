### `char *JSON_GET_STR_A(JSON json, int index)`

### Description

Retrieves string value from JSON array.

### Returns

Pointer to the string. If the element of required *name* doesn't exist, empty string is returned.

### Example
```source.c++
OUT("<p>0-th element: %s</p>", JSON_GET_STR_A(json, 0));
```
