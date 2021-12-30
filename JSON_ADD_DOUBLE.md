### `void JSON_ADD_DOUBLE(JSON *json, const char *name, double val)`

### Description

Adds double value to JSON object.

### Returns

None

### Example
```source.c++
JSON j={0};
JSON_ADD_DOUBLE(&j, "income", 12345.67);
```
See more advanced example in [JSON_ADD_STR_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_STR_A).