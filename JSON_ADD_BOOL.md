### `void JSON_ADD_BOOL(JSON *json, const char *name, bool val)`

### Description

Adds boolean value to JSON object.

### Returns

None

### Example
```source.c++
JSON j={0};
JSON_ADD_BOOL(&j, "married", false);
```
See more advanced example in [JSON_ADD_STR_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_STR_A).