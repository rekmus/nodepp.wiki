### `void JSON_ADD_INT(JSON *json, const char *name, int val)`

### Description

Adds integer value to JSON object.

### Returns

None

### Example
```source.c++
JSON j={0};
JSON_ADD_INT(&j, "age", 25);
```
See more advanced example in [JSON_ADD_STR_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_STR_A).