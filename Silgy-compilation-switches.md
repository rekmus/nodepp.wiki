Because speed is Silgy's priority, every possible decision is taken at a compile time rather than at runtime. Therefore, unless you specify you want to use some features, they won't be in your executable.

Define the switches in [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h):

```source.c++
#define HTTPS
#define DBMYSQL
```

### APP_ERROR_PAGE
Render your own error page. You also need to define:

```source.c++
void silgy_app_error_page(int ci, int code)
```
in `silgy_app.cpp`.

### ASYNC
Enable asynchronous module.

Asynchronous module provides communication between main [silgy_app](https://github.com/silgy/silgy/blob/master/src/silgy_app.cpp) process and [silgy_svc](https://github.com/silgy/silgy/blob/master/src/silgy_svc.cpp) process(es).

If defined, the server opens two queues at the start: one for requests, one for responses. Then the app can use [CALL_ASYNC](https://github.com/silgy/silgy/wiki/CALL_ASYNC) macros to call the services defined in [silgy_svc.cpp](https://github.com/silgy/silgy/blob/master/src/silgy_svc.cpp), and [silgy_app_continue()](https://github.com/silgy/silgy/wiki/silgy_app_continue) will be called when the response arrives.

Sample service module is [pretty simple](https://github.com/silgy/silgy/blob/master/src/silgy_svc.cpp). Compile it with [ms](https://github.com/silgy/silgy/blob/master/src/ms) script.

Note that mq is only available on Linux/UNIX platforms. I'm experimenting with Windows IPC, however it's not ready yet.

### ASYNC_AUSES

Share application user session (auses) between main (gateway) and service modules.

### BLACKLISTAUTOUPDATE

Automatically add malicious IPs to the file defined in *blockedIPList*.

### DBMYSQL

Open MySQL connection at the start and close it during clean up. Use *dbHost*, *dbPort*, *dbName*, *dbUser* and *dbPassword*.

### DBMYSQLRECONNECT

[DBMYSQL](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#dbmysql) compilation switch is required.

Open MySQL connection with auto-reconnect option. I recommend not to use this option at the beginning, until you're familiar with MySQL settings, for reconnect happens quietly and without you knowing, this may be impacting your app's performance. However, if you know what [wait_timeout](https://dev.mysql.com/doc/refman/5.7/en/server-system-variables.html#sysvar_wait_timeout) is and you know how often you may expect those quiet reconnects, by all means — use it.

### DOMAINONLY

Always redirect to APP_DOMAIN.

### DONT_LOOK_FOR_INDEX

By default, when there's a plain `GET /` request, and `res/index.html` is present, Silgy serves it. Use this flag to disable this.

### DONT_RESCAN_RES

By default, Silgy engine rescans `res` and `resmin` directories every 60 seconds, rereading the files when changed. Use this flag to disable this.

### DONT_RESET_AUS_ON_LOGOUT

By default, Silgy engine calls app_uses_reset() upon explicit user logout. Use this flag to disable it.

### DUMP

Highest level debug output. Use with care, as this may produce quite a huge log files.

### HTTPS

Use HTTPS. Both ports will be open and listened to.

1. If you haven't done so, install OpenSSL:

    ```
    sudo yum install openssl-devel
    ```

2. Get a certificate and set *certFile*, *keyFile* and optionally *certChainFile* in config. [Let's Encrypt](https://letsencrypt.org/) is a good place to get one for free. Their certs are accepted by all popular browsers.

3. Add OpenSSL libraries to [m](https://github.com/silgy/silgy/blob/master/src/m), so it would look like this:

    ```
    g++ silgy_app.cpp \
    ../lib/silgy_eng.c ../lib/silgy_lib.c ../lib/silgy_usr.c \
    -s -O3 \
    -lssl -lcrypto \
    -o ../bin/silgy_app
    ```

### ICONV

Enable [silgy_convert()](https://github.com/silgy/silgy/wiki/silgy_convert). On Windows, you also need to add iconv library to [m.bat](https://github.com/silgy/silgy/blob/master/src/m.bat):

```
g++ silgy_app.cpp ^
..\lib\silgy_eng.c ..\lib\silgy_lib.c ..\lib\silgy_usr.c ^
-s -O3 ^
-lws2_32 -lpsapi -liconv ^
-o silgy_app ^
-static
```

### JSON_NO_AUTO_AMPERSANDS

Don't add ampersands to [CALL_REST()](https://github.com/silgy/silgy/wiki/Silgy-functions-and-macros#rest) and [JSON_xxx](https://github.com/silgy/silgy/wiki/Silgy-functions-and-macros#json) macros.

### MEM_TINY, MEM_SMALL, MEM_MEDIUM, MEM_LARGE, MEM_HUGE

Sets the memory model.

macro|max connections|max user sessions|memory used by Silgy Hello World
-----|--------------:|----------------:|-----------------:
MEM_TINY|10|10|20 MB (0.02 GB)
MEM_SMALL (default)|20|10|23.45 MB (0.02 GB)
MEM_MEDIUM|200|100|74.56 MB (0.07 GB)
MEM_LARGE|1000|500|290.53 MB (0.28 GB)
MEM_HUGE|5000|2500|1 370.35 MB (1.34 GB)

When all the connections or sessions are taken, the next request will receive status 503.

Note 1. Max connections will never exceed FD_SETSIZE-2.

Note 2. Memory requirements heavily depend on your application profile, particularily on how much data you want to store in each user session. Current memory usage is printed at the beginning and at the end of each log file, like this:
```
Memory: 13 216 kB (12.91 MB / 0.01 GB)
```

### MSG_FORMAT_JSON

By default, [OUT_MSG_DESCRIPTION()](https://github.com/silgy/silgy/wiki/OUT_MSG_DESCRIPTION) macro sends message description to the browser in pipe-delimited format:
```
code|category|message
```
When this flag is set, it sends it in the following format:
```
{"code":0,"category":"OK","message":"OK"}
```

### NO_IDENTITY

By default Silgy introduces itself in HTTP headers, with `Server: Silgy`. Use this flag to disable this.

### OUTCHECKREALLOC, OUTCHECK, OUTFAST

Sets the [OUT()](https://github.com/silgy/silgy/wiki/OUT) and [OUT_BIN()](https://github.com/silgy/silgy/wiki/OUT_BIN) mode. Initially, all the output buffers are of OUT_BUFSIZE size (currently 256 kB) and they may or may not be resized if necessary.

macro|notes
-----|-----
OUTCHECKREALLOC (default)|Every write checks available space, resize if necessary
OUTCHECK|Every write checks available space, stop writing when exhausted
OUTFAST|No check, therefore fastest

### QS_DEF_HTML_ESCAPE, QS_DEF_SQL_ESCAPE, QS_DEF_DONT_ESCAPE

Sets the [QS](https://github.com/silgy/silgy/wiki/QS) mode.

macro|notes
-----|-----
QS_DEF_HTML_ESCAPE (default)|HTML-escape value, i.e. ' will become &amp;apos;
QS_DEF_SQL_ESCAPE|SQL-escape value, i.e. ' will become \\'
QS_DEF_DONT_ESCAPE|Don't escape value

### REST_CALL_DONT_CACHE_ADDRINFO
By default [CALL_REST()](https://github.com/silgy/silgy/wiki/RESTful-calls-from-Silgy) caches last 100 addresses to avoid unnecessary DNS querying. Use this flag to disable this.

### USERS

Use [users module](https://github.com/silgy/silgy/wiki/USERS-Module). It provides an API for handling all registered users logic, including common things like i.e. password reset. You need to have [DBMYSQL](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#dbmysql) defined as well.

### USERSBYEMAIL

[USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch is required.

Use email to authenticate users. Mutually exclusive with [USERSBYLOGIN](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#usersbylogin).

### USERSBYLOGIN

[USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch is required.

Use login to authenticate users. Mutually exclusive with [USERSBYEMAIL](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#usersbyemail).
