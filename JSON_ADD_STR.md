### `void JSON_ADD_STR(JSON *json, const char *name, const char *str)`

### Description

Adds string value to JSON object.

### Returns

None

### Example
```source.c++
JSON j={0};
JSON_ADD_STR(&j, "name", "John Smith");
```
See more advanced example in [JSON_ADD_STR_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_STR_A).