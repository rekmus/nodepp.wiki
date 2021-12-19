### `void npp_app_user_logout(int ci)`

### Description

Called when downgrading logged in user session to anonymous.

There's no guarantee that *ci* indicates the actual connection, as it may be called well after user agent had disconnected (as timeouted session). It's provided only for a convenience, to be able to use usual macros accessing session data, i.e. [SESSION](https://github.com/rekmus/nodepp/wiki/SESSION), [SESSION_DATA](https://github.com/rekmus/nodepp/wiki/SESSION_DATA), [SET_USER_STR](https://github.com/rekmus/nodepp/wiki/SET_USER_STR), etc.

Learn about [sessions in Node++](https://github.com/rekmus/nodepp/wiki/Sessions-in-Node++).

### Returns

None

### Example
```source.c++
```

### Notes

Requires [NPP_USERS](https://github.com/rekmus/nodepp/wiki/Node++-compilation-switches#users) compilation switch.
