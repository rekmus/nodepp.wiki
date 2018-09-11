### `int SET_USER_INT(const char *key, long value)`

### Description

Saves user (long) integer setting in `users_settings` table. If the setting already exists, it's overwritten.

### Returns

Returns OK or one of the error codes:

* ERR_INT_SERVER_ERROR

### Example
```source.c++
SET_USER_INT("last_order_id", order_id);
```

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
