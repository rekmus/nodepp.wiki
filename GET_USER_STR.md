### `int GET_USER_STR(const char *key, char *value)`

### Description

Retrieves user string setting from `users_settings` table.

### Returns

Returns OK or one of the error codes:

* ERR_NOT_FOUND
* ERR_INT_SERVER_ERROR

### Example
```source.c++
char page[64];
GET_USER_STR("last_page", page);
```

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
