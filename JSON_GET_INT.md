### `bool JSON_GET_INT(JSON *json, const char *name, int *retval)`

### Description

Retrieves integer value from JSON object.

### Returns

TRUE if element has been found, otherwise FALSE.

### Example
```source.c++
OUT("<p>Age: %d</p>", JSON_GET_INT(&json, "age"));
```
