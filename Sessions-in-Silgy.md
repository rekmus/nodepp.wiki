## Overview

Silgy provides a session mechanism.

A session can be in one of the two states: *anonymous* or *logged in*. Anonymous session is identified with `as` cookie, whereas logged in with `ls` cookie.

There are two factors affecting whether the first HTTP request from a client starts a session or not:

1. Default resource authorization level for the entire application, set with [DEF_RES_AUTH_LEVEL](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants). If not set, it's AUTH_LEVEL_NONE, which means that – unless set with [silgy_set_auth_level()](https://github.com/silgy/silgy/wiki/silgy_set_auth_level) – there are no sessions.

2. Authorization level set for a particular resource with [silgy_set_auth_level()](https://github.com/silgy/silgy/wiki/silgy_set_auth_level). It has a priority over DEF_RES_AUTH_LEVEL.

## Authorization levels

Logged in session has its authorization level, read from the `users` table upon creation. Authorization level can have one of the following values:

macro|value|notes
-----| ---:|-----
AUTH_LEVEL_NONE|0|No user session is required.
AUTH_LEVEL_ANONYMOUS|1|Anonymous user session is required. If there's no valid **as** cookie, anonymous user session is started.
AUTH_LEVEL_LOGGEDIN|2|Logged in user session is required. If request does not have valid **ls** cookie, it's redirected to URI defined in [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h) APP_LOGIN_URI.
AUTH_LEVEL_USER<br>AUTH_LEVEL_CUSTOMER<br>AUTH_LEVEL_STAFF<br>AUTH_LEVEL_MODERATOR<br>AUTH_LEVEL_ADMIN<br>AUTH_LEVEL_ROOT|10<br>20<br>30<br>40<br>50<br>100|User has to have at least matching auth_level. Otherwise request will receive 404 (security by obscurity).

Static resources always have AUTH_LEVEL_NONE.

## Session data structures

There are two data sets holding session information:

1. Engine, defined in silgy.h

    ```source.c++
    typedef struct {
        char    sesid[SESID_LEN+1];
        /* connection data */
        char    ip[INET_ADDRSTRLEN];
        char    uagent[MAX_VALUE_LEN+1];
        char    referer[MAX_VALUE_LEN+1];
        char    lang[LANG_LEN+1];
        bool    logged;
        /* users table record */
        long    uid;
        char    login[LOGIN_LEN+1];
        char    email[EMAIL_LEN+1];
        char    name[UNAME_LEN+1];
        char    phone[PHONE_LEN+1];
        char    about[ABOUT_LEN+1];
        char    login_tmp[LOGIN_LEN+1];
        char    email_tmp[EMAIL_LEN+1];
        char    name_tmp[UNAME_LEN+1];
        char    phone_tmp[PHONE_LEN+1];
        char    about_tmp[ABOUT_LEN+1];
        short   auth_level;
        time_t  last_activity;
    } usession_t;
    ```

2. Application, defined in silgy_app.h

    ```source.c++
    typedef struct {
        char dummy;
        // add your own struct members here
    } ausession_t;
    ```

    This part is meant to be extended by a framework user.

## Session vs Connection

If a session has been created, every active connection keeps the pointer to it. Therefore, connection index (`ci`) can be used to access current session data. [US](https://github.com/silgy/silgy/wiki/US) and [AUS](https://github.com/silgy/silgy/wiki/AUS) macros are provided for this.

## Upgrading / downgrading the session

These terms are used to indicate session state change.

* Upgrade means switching the session state to *logged in*, after successful authentication. The engine then calls [silgy_app_user_login()](https://github.com/silgy/silgy/wiki/silgy_app_user_login).

* Downgrade means switching the session state back to *anonymous*. The engine then calls [silgy_app_user_logout()](https://github.com/silgy/silgy/wiki/silgy_app_user_logout).

[LOGGED](https://github.com/silgy/silgy/wiki/LOGGED) macro can be used to check whether current session is in *logged in* state.

## Closing the session

Anonymous session can be closed in one of the following circumstances:

* Server responded with status 400, 401, 403, 404 (does not apply to favicon.ico and apple-touch-icon.png), 500 or 503
* [silgy_app_session_init()](https://github.com/silgy/silgy/wiki/silgy_app_session_init) returned *false*
* Session has been inactive for USES_TIMEOUT seconds

Logged in sessions are not closed but downgraded to anonymous. This can happen either by calling [silgy_usr_logout()](https://github.com/silgy/silgy/wiki/silgy_usr_logout) or after being inactive for LUSES_TIMEOUT seconds.

## ASYNC requests

Engine user session is always shared between the master (gateway) process (silgy_app) and the services (silgy_svc). For the application part to be shared, ASYNC_AUSES needs to be defined in silgy_app.h. In this case, make sure the message queue buffers are large enough for your ausession_t. Those can be set using APP_ASYNC_REQ_MSG_SIZE and APP_ASYNC_RES_MSG_SIZE. Current structures' sizes are always logged at startup, i.e.:

```
ASYNC req.hdr size = 2568 B (2 kB / 0.00 MB)
ASYNC req     size = 8192 B (8 kB / 0.01 MB)
ASYNC res.hdr size = 1672 B (1 kB / 0.00 MB)
ASYNC res     size = 8192 B (8 kB / 0.01 MB)
```
