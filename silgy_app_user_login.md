### `bool silgy_app_user_login(int ci)`

### Description

Called after successful authentication (using password or cookie), when user session is upgraded from anonymous to logged in.

Learn about [sessions in Silgy](https://github.com/silgy/silgy/wiki/Sessions-in-Silgy).

### Returns

*true* if everything OK. Returning *false* will cause the session to be downgraded back to anonymous and [silgy_app_user_logout()](https://github.com/silgy/silgy/wiki/silgy_app_user_logout) will be called.

### Example
```source.c++
```

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
