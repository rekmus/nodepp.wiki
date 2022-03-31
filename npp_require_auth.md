### `void npp_require_auth(const char *host, const char *path, char level)`

### Description

Sets required authorization level for the path.

*host* indicates host with [NPP_MULTI_HOST](https://github.com/rekmus/nodepp/wiki/Node++-compilation-switches), otherwise can be NULL.

*level* can have one of the following values:

macro|value|notes
-----| ---:|-----
AUTH_LEVEL_NONE|0|No session is required.
AUTH_LEVEL_ANONYMOUS|1|Anonymous session is required. If there's no valid **as** cookie, anonymous user session is started.
AUTH_LEVEL_LOGGEDIN|2|Authenticated session is required. If request does not have valid **ls** cookie, it's redirected to URI defined in [npp_app.h](https://github.com/rekmus/nodepp/blob/master/src/npp_app.h) NPP_LOGIN_URI.
AUTH_LEVEL_USER<br>AUTH_LEVEL_CUSTOMER<br>AUTH_LEVEL_STAFF<br>AUTH_LEVEL_MODERATOR<br>AUTH_LEVEL_ADMIN<br>AUTH_LEVEL_ROOT|10<br>20<br>30<br>40<br>50<br>100|User has to have at least matching auth_level. Otherwise request will receive 404 (security by obscurity).
AUTH_LEVEL_NOBODY|125|Provided for whitelist-based access model, when high security is required. Meant only for NPP_REQUIRED_AUTH_LEVEL. If set to AUTH_LEVEL_NOBODY, only resources explicitly set via npp_require_auth() will be accessible.

Resources not set with npp_require_auth() get default level specified in [npp_app.h](https://github.com/rekmus/nodepp/blob/master/src/npp_app.h) NPP_REQUIRED_AUTH_LEVEL or in [npp_add_host](https://github.com/rekmus/nodepp/wiki/npp_add_host). For more information see [Sessions in Node++](https://github.com/rekmus/nodepp/wiki/Sessions-in-Node++).

Static resources always have AUTH_LEVEL_NONE.

### Returns

None

### Example
```source.c++
// in npp_app_init()
npp_require_auth(NULL, "about",      AUTH_LEVEL_NONE);
npp_require_auth(NULL, "dashboard",  AUTH_LEVEL_LOGGEDIN);
npp_require_auth("foo.com", "blockIP",    AUTH_LEVEL_ADMIN);
npp_require_auth("foo.com", "api/users*", AUTH_LEVEL_ADMIN);
```
