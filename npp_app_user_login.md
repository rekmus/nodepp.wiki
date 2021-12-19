### `bool npp_app_user_login(int ci)`

### Description

Called after successful authentication (using password or cookie), when user session is upgraded from anonymous to logged in.

Learn about [sessions in Node++](https://github.com/rekmus/nodepp/wiki/Sessions-in-Node++).

### Returns

*true* if everything OK. Returning *false* will cause the session to be downgraded back to anonymous and [npp_app_user_logout()](https://github.com/rekmus/nodepp/wiki/npp_app_user_logout) will be called.

### Example
```source.c++
```

### Notes

Requires [NPP_USERS](https://github.com/rekmus/nodepp/wiki/Node++-compilation-switches#users) compilation switch.
