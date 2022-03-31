### `bool JSON_GET_STR(JSON *json, const char *name, char *retval, size_t maxlen)`

### Description

Retrieves string value from JSON object. If *name* is of different type (i.e. integer) then string representation will be returned.

### Returns

TRUE if element has been found, otherwise FALSE.

### Example
```source.c++
OUT("<p>Name: %s</p>", JSON_GET_STR(&json, "name"));
// if "age" is of type integer, both will work:
OUT("<p>Age: %d</p>", JSON_GET_INT(&json, "age"));
OUT("<p>Age: %s</p>", JSON_GET_STR(&json, "age"));
```
