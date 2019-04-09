### `void silgy_add_message(int code, const char *lang, const char *message, ...)`

### Description

Adds error message. It then can be retrieved with [silgy_message](https://github.com/silgy/silgy/wiki/silgy_message) and [silgy_message_lang](https://github.com/silgy/silgy/wiki/silgy_message_lang). *lang* and *message* have to be the NULL-terminated strings.

### Returns

None

### Example
```source.c++
silgy_add_message(ERR_PASSWORD_TOO_SHORT, "EN-US", "Password must be at least %d characters long", MIN_PASSWORD_LEN);
```
