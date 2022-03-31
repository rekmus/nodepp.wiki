### `bool JSON_GET_DOUBLE(JSON *json, const char *name, double *retval)`

### Description

Retrieves double value from JSON object.

### Returns

TRUE if element has been found, otherwise FALSE.

### Example
```source.c++
OUT("<p>Balance: %.2lf</p>", JSON_GET_DOUBLE(&json, "balance"));
```
