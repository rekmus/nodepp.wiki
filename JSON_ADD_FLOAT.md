### `void JSON_ADD_FLOAT(JSON *json, const char *name, double val)`

### Description

Adds float value to JSON object.

### Returns

None

### Example
```source.c++
JSON j={0};
JSON_ADD_FLOAT(&j, "income", 12345.67);
```
See more advanced example in [JSON_ADD_STR_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_STR_A).