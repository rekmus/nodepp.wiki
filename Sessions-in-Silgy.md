## Overwiew

Silgy provides a session mechanism.

The session can be in one of the two states: *anonymous* or *logged in*. Anonymous session is identified with `as` cookie, whereas logged in with `ls` cookie.

There are two factors affecting whether request starts a session or not:

1. Default authorization level, set with APP_DEF_AUTH_LEVEL in silgy_app.h. If not set, it's AUTH_LEVEL_NONE, which means that ‒ unless set with [silgy_set_auth_level()](https://github.com/silgy/silgy/wiki/silgy_set_auth_level) ‒ there are no sessions.

2. Authorization level set for a particular resource with [silgy_set_auth_level()](https://github.com/silgy/silgy/wiki/silgy_set_auth_level).
