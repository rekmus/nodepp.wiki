### `void silgy_set_auth_level(const char *path, char level)`

### Description

Sets required authorization level for the path.

*level* can have one of the following values:

macro|value|notes
-----| ---:|-----
AUTH_LEVEL_NONE|0|No user session is required.
AUTH_LEVEL_ANONYMOUS|1|Anonymous user session is required. If there's no valid **as** cookie, anonymous user session is started.
AUTH_LEVEL_LOGGEDIN|2|Logged in user session is required. If request does not have valid **ls** cookie, it's redirected to URI defined in [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h) APP_LOGIN_URI.
AUTH_LEVEL_USER<br>AUTH_LEVEL_CUSTOMER<br>AUTH_LEVEL_STAFF<br>AUTH_LEVEL_MODERATOR<br>AUTH_LEVEL_ADMIN<br>AUTH_LEVEL_ROOT|10<br>20<br>30<br>40<br>50<br>100|User has to have at least matching auth_level. Otherwise request will receive 404 (security by obscurity).
AUTH_LEVEL_NOBODY|125|Provided for whitelist-based access model, when high security is required. Meant only for DEF_RES_AUTH_LEVEL. If set to AUTH_LEVEL_NOBODY, only resources explicitly set via silgy_set_auth_level() will be accessible.

Resources not set with silgy_set_auth_level() get default level specified in [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h) DEF_RES_AUTH_LEVEL. For more information see [Sessions in Silgy](https://github.com/silgy/silgy/wiki/Sessions-in-Silgy).

Static resources always have AUTH_LEVEL_NONE.

### Returns

None

### Example
```source.c++
// in silgy_app_init()
silgy_set_auth_level("about", AUTH_LEVEL_NONE);
silgy_set_auth_level("dashboard", AUTH_LEVEL_LOGGEDIN);
silgy_set_auth_level("blockIP", AUTH_LEVEL_ADMIN);
silgy_set_auth_level("api/users*", AUTH_LEVEL_ADMIN);
```
