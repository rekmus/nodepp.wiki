### `void silgy_app_user_logout(int ci)`

### Description

Called when downgrading logged in user session to anonymous.

There's no guarantee that *ci* indicates the actual connection, as it may be called well after user agent had disconnected (as timeouted session). It's provided only for a convenience, to be able to use usual macros accessing session data, i.e. [US](https://github.com/silgy/silgy/wiki/US), [AUS](https://github.com/silgy/silgy/wiki/AUS), [SET_USER_STR](https://github.com/silgy/silgy/wiki/SET_USER_STR), etc.

Learn about [sessions in Silgy](https://github.com/silgy/silgy/wiki/Sessions-in-Silgy).

### Returns

None

### Example
```source.c++
```

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
