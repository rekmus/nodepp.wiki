### `double JSON_GET_DOUBLE(JSON *json, const char *name)`

### Description

Retrieves double value from JSON object.

### Returns

Retrieved value.

### Example
```source.c++
OUT("<p>Balance: %.2lf</p>", JSON_GET_DOUBLE(&json, "balance"));
```
