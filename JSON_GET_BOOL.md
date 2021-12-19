### `bool JSON_GET_BOOL(JSON *json, const char *name)`

### Description

Retrieves boolean value from JSON object.

### Returns

Retrieved value.

### Example
```source.c++
OUT("<p>Married: %s</p>", JSON_GET_BOOL(&json, "married")?"yes":"no");
```
