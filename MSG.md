### `char *MSG(int code)`

### Description

Retrieves error message. *code* is one of the [error codes](https://github.com/rekmus/nodepp/wiki/Node++-error-codes) or user-defined and added with [npp_add_message()](https://github.com/rekmus/nodepp/wiki/npp_add_message).

### Returns

Pointer to the string.

### Example
```source.c++
// Language-specific version of the message will be displayed:
OUT("<p>%s</p>", MSG(ERR_NOT_FOUND));
```
