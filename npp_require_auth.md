### `void npp_require_auth(const char *path, char level)`

### Description

Sets required authorization level for the path.

*level* can have one of the following values:

macro|value|notes
-----| ---:|-----
AUTH_LEVEL_NONE|0|No user session is required.
AUTH_LEVEL_ANONYMOUS|1|Anonymous user session is required. If there's no valid **as** cookie, anonymous user session is started.
AUTH_LEVEL_LOGGEDIN|2|Logged in user session is required. If request does not have valid **ls** cookie, it's redirected to URI defined in [npp_app.h](https://github.com/rekmus/nodepp/blob/master/src/npp_app.h) APP_LOGIN_URI.
AUTH_LEVEL_USER<br>AUTH_LEVEL_CUSTOMER<br>AUTH_LEVEL_STAFF<br>AUTH_LEVEL_MODERATOR<br>AUTH_LEVEL_ADMIN<br>AUTH_LEVEL_ROOT|10<br>20<br>30<br>40<br>50<br>100|User has to have at least matching auth_level. Otherwise request will receive 404 (security by obscurity).
AUTH_LEVEL_NOBODY|125|Provided for whitelist-based access model, when high security is required. Meant only for NPP_REQUIRED_AUTH_LEVEL. If set to AUTH_LEVEL_NOBODY, only resources explicitly set via npp_require_auth() will be accessible.

Resources not set with npp_set_auth_level() get default level specified in [npp_app.h](https://github.com/rekmus/nodepp/blob/master/src/npp_app.h) NPP_REQUIRED_AUTH_LEVEL. For more information see [Sessions in Node++](https://github.com/rekmus/nodepp/wiki/Sessions-in-Node++).

Static resources always have AUTH_LEVEL_NONE.

### Returns

None

### Example
```source.c++
// in npp_app_init()
npp_require_auth("about",      AUTH_LEVEL_NONE);
npp_require_auth("dashboard",  AUTH_LEVEL_LOGGEDIN);
npp_require_auth("blockIP",    AUTH_LEVEL_ADMIN);
npp_require_auth("api/users*", AUTH_LEVEL_ADMIN);
```
