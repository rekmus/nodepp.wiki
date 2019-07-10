### `char *MSG(int code)`

### Description

Retrieves error message.

### Returns

Pointer to the string.

### Example
```source.c++
// Language-specific version of the message will be displayed:
OUT("<p>Error: %s</p>", MSG(ERR_NOT_FOUND));
```
