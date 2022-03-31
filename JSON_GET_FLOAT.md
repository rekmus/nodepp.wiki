### `bool JSON_GET_FLOAT(JSON *json, const char *name, float *retval)`

### Description

Retrieves float value from JSON object.

### Returns

TRUE if element has been found, otherwise FALSE.

### Example
```source.c++
OUT("<p>Balance: %.2f</p>", JSON_GET_FLOAT(&json, "balance"));
```
