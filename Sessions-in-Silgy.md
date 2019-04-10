## Overwiew

Silgy provides a session mechanism.

The session can be in one of the two states: *anonymous* or *logged in*. Anonymous session is identified with `as` cookie, whereas logged in with `ls` cookie.

There are two factors affecting whether request starts a session or not:

1. Default authorization level, set with APP_DEF_AUTH_LEVEL in silgy_app.h. If not set, it's AUTH_LEVEL_NONE, which means that ‒ unless set with [silgy_set_auth_level()](https://github.com/silgy/silgy/wiki/silgy_set_auth_level) ‒ there are no sessions.

2. Authorization level set for a particular resource with [silgy_set_auth_level()](https://github.com/silgy/silgy/wiki/silgy_set_auth_level).

## Authorization levels

Authorization level can have one of the following values:

macro|notes
-----|-----
AUTH_LEVEL_NONE|No user session is required.
AUTH_LEVEL_ANONYMOUS|Anonymous user session is required. If there's no valid **as** cookie, anonymous user session is started.
AUTH_LEVEL_LOGGEDIN|Logged in user session is required. If request does not have valid **ls** cookie, it's redirected to URI defined in [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h) APP_LOGIN_URI.
AUTH_LEVEL_ADMIN|Logged in as admin is required. If USERSBYLOGIN is used, current user must be "admin" or — if USERSBYEMAIL is used — current user must be equal to APP_ADMIN_EMAIL in [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h). Otherwise request will receive 404 (security by obscurity).

Resources not set with `silgy_set_auth_level()` get default level specified in [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h) APP_DEF_AUTH_LEVEL.

Static resources always have AUTH_LEVEL_NONE.

## Session data structures

There are two data sets holding session information: engine ‒ `usession_t` and application ‒ `ausession_t`.
