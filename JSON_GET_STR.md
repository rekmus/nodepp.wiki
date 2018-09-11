### `char *JSON_GET_STR(JSON json, const char *name)`

### Description

Retrieves string value from JSON object.

### Returns

Pointer to the string. If the element of required *name* doesn't exist, empty string is returned.

### Example
```source.c++
OUT("<p>Name: %s</p>", JSON_GET_STR(json, "name"));
```
