### `char *npp_message(int code)`

### Description

Returns error message matching given [error code](https://github.com/rekmus/nodepp/wiki/Node++-error-codes). Message matching user session language (obtained from user agent's Accept-Language) is returned if found. See [npp_add_message()](https://github.com/rekmus/nodepp/wiki/npp_add_message).

### Returns

Pointer to a NULL-terminated message string.
