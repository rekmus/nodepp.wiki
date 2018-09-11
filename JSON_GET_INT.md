### `long JSON_GET_INT(JSON json, const char *name)`

### Description

Retrieves (long) integer value from JSON object.

### Returns

Retrieved value.

### Example
```source.c++
OUT("<p>Age: %d</p>", JSON_GET_INT(json, "age"));
```
