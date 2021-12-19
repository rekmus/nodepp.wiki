### `void npp_add_message(int code, const char *lang, const char *message, ...)`

### Description

Adds error message. It then can be retrieved with [MSG()](https://github.com/rekmus/nodepp/wiki/MSG).

### Returns

None

### Example
```source.c++
npp_add_message(ERR_PASSWORD_TOO_SHORT, "EN-US", "Password must be at least %d characters long", NPP_MIN_PASSWORD_LEN);
```
