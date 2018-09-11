### `int SET_USER_STR(const char *key, const char *value)`

### Description

Sets user string setting in `users_settings` table.

### Returns

Returns OK or one of the error codes:

* ERR_INT_SERVER_ERROR

### Example
```source.c++
SET_USER_STR("last_page", REQ_URI);
```

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
