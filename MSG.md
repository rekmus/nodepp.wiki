### `char *MSG(int code)`

### Description

Retrieves error message. *code* is one of the [error codes](https://github.com/silgy/silgy/wiki/Silgy-error-codes) or user-defined and added with [silgy_add_message()](https://github.com/silgy/silgy/wiki/silgy_add_message).

### Returns

Pointer to the string.

### Example
```source.c++
// Language-specific version of the message will be displayed:
OUT("<p>Error: %s</p>", MSG(ERR_NOT_FOUND));
```
