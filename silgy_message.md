### `char *silgy_message(int code)`

### Description

Returns error message matching given [error code](https://github.com/silgy/silgy/wiki/Silgy-error-codes). Message matching user session language (obtained from user agent's Accept-Language) is returned if found. See [silgy_add_message()](https://github.com/silgy/silgy/wiki/silgy_add_message).

### Returns

Pointer to a NULL-terminated message string.
