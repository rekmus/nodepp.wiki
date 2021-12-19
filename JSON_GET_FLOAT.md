### `double JSON_GET_FLOAT(JSON *json, const char *name)`

### Description

Retrieves float value from JSON object.

### Returns

Retrieved value.

### Example
```source.c++
OUT("<p>Balance: %.2f</p>", JSON_GET_FLOAT(&json, "balance"));
```
