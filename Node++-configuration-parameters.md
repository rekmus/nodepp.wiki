At startup, Node++ engine looks for `silgy.conf` in `$NPP_DIR/bin` directory. If not found, it tries current directory. If still not found, it sets the default values.

Example `silgy.conf`:

```
# ----------------------------------------------------------------------------
# between 0...4 (most detailed)
logLevel=4
logToStdout=0
logCombined=0

# ----------------------------------------------------------------------------
# ports
httpPort=80
httpsPort=443

# ----------------------------------------------------------------------------
# HTTPS
certFile=/etc/letsencrypt/live/example.com/fullchain.pem
certChainFile=/etc/letsencrypt/live/example.com/chain.pem
keyFile=/etc/letsencrypt/live/example.com/privkey.pem

# ----------------------------------------------------------------------------
# database connection details
#dbHost=                # not required if local
#dbPort=                # not required if local
dbName=mydatabase
dbUser=mysqluser
dbPassword=mysqlpassword

# ----------------------------------------------------------------------------
# IP blacklist
blockedIPList=/home/ec2-user/web/bin/blacklist.txt

# ----------------------------------------------------------------------------
# setting this to 1 will add _t to the log file name
# slightly different behaviour with https redirections
test=0

# ----------------------------------------------------------------------------
# Custom params
myParam1=someValue
myParam2=someOtherValue
```

Parameters are case sensitive.

Apart from predefined parameters, you can add your own and read them in [npp_app_init()](https://github.com/rekmus/nodepp/wiki/npp_app_init) with [npp_read_param_str()](https://github.com/rekmus/nodepp/wiki/npp_read_param_str) and [npp_read_param_int()](https://github.com/rekmus/nodepp/wiki/npp_read_param_int).

Parameter|Description|Default
-----|-----|-----
ASYNCDefTimeout|Default timeout for [CALL_ASYNC](https://github.com/rekmus/nodepp/wiki/CALL_ASYNC)|30
ASYNCId|Unique id (integer) to distinguish instances of the same application on the same computer, as they need the separate queue sets|
blockedIPList|Blocked IP file name|
certChainFile|Certificate chain file when [HTTPS](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
certFile|Certificate file when [HTTPS](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
dbHost|MySQL host name or address when [DBMYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
dbName|MySQL database name when [DBMYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
dbPassword|MySQL database password when [DBMYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
dbPort|MySQL port number when [DBMYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|0
dbUser|MySQL databse user name when [DBMYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
httpPort|HTTP port to listen to. Ovewrittable by a command line argument.|80
httpsPort|HTTPS port to listen to|443
keyFile|Private key file when [HTTPS](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
logCombined|0 = Common Log Format, 1 = Combined Log Format|0
logLevel|Log level corresponding to [logging macros](https://github.com/rekmus/nodepp/wiki/Node++-functions-and-macros#logging): 0 = no log file, 1 = errors only, 2 = up to warnings, 3 = up to info, 4 = up to debug|3
logToStdout|Log to stdout instead of a file|0
RESTTimeout|[CALL_REST](https://github.com/rekmus/nodepp/wiki/CALL_REST) timeout (ms)|1000
test|When set to 1, there's a different behaviour when [DOMAINONLY](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is set, blocked IP list is ignored, as well as Upgrade-Insecure-Requests, and there's `_t` attached to a log file name|0
usersRequireAccountActivation|Require user account activation via link emailed to user|0
watcherLogLevel|Log level for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|0
watcherLogToStdout|Log to stdout for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|0
watcherLogRestart|Log level for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher) if restart is performed|3
watcherStartCmd|Start command for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|sudo $NPP_DIR/bin/silgystart
watcherStopCmd|Stop command for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|sudo $NPP_DIR/bin/silgystop
watcherWait|Wait between stop and start (in seconds) for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|10
whiteList|Whitelist file name. If present, only addresses from the list will be allowed to connect.|
