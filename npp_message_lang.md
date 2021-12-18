### `char *npp_message_lang(int ci, int code)`

### Description

Returns error message matching given [error code](https://github.com/rekmus/nodepp/wiki/Node++-error-codes). It tries to get the message matching user agent's primary language. If it's not available, it returns the first message on the list, regardless of the language.

### Returns

Pointer to a NULL-terminated message string.
