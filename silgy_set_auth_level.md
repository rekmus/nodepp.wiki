### `void silgy_set_auth_level(const char *resource, char level)`

### Description

Sets required authorization level for the resource.

*level* can have one of the following values:

macro|notes
-----|-----
AUTH_LEVEL_NONE|No user session is required.
AUTH_LEVEL_ANONYMOUS|Anonymous user session is required. If there's no valid **as** cookie, anonymous user session is started.
AUTH_LEVEL_LOGGEDIN|Logged in user session is required. If request does not have valid **ls** cookie, it's redirected to URI defined in [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h) APP_LOGIN_URI.
AUTH_LEVEL_USER<br>AUTH_LEVEL_CUSTOMER<br>AUTH_LEVEL_STAFF<br>AUTH_LEVEL_MODERATOR<br>AUTH_LEVEL_ADMIN<br>AUTH_LEVEL_ROOT|User has to have at least matching auth_level. Otherwise request will receive 404 (security by obscurity).

Resources not set with silgy_set_auth_level() get default level specified in [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h) DEF_RES_AUTH_LEVEL.

[Static resources](https://github.com/silgy/silgy#static-resources) always have AUTH_LEVEL_NONE.

### Returns

None

### Example
```source.c++
// in silgy_app_init()
silgy_set_auth_level("about", AUTH_LEVEL_NONE);
silgy_set_auth_level("dashboard", AUTH_LEVEL_LOGGEDIN);
silgy_set_auth_level("blockIP", AUTH_LEVEL_ADMIN);
```
