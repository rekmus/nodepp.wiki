At startup, Node++ engine looks for `npp.conf` in `$NPP_DIR/bin` directory. If not found, it tries current directory. If still not found, it sets the default values.

Example `npp.conf`:

```
# ----------------------------------------------------------------------------
# Node++ application configuration file
# This file should be placed in $NPP_DIR/bin
#
# By default it's read at startup only
# With NPP_ENABLE_RELOAD_CONF defined in npp_app.h
# it can be reloaded online by sending
# POST /npp_reload_conf from its host (i.e. using curl)
# ----------------------------------------------------------------------------

# ----------------------------------------------------------------------------
# Log level: between 0...4 (most detailed)

logLevel=3
logToStdout=0
logCombined=1


# ----------------------------------------------------------------------------
# Ports

httpPort=8080
httpsPort=8443


# ----------------------------------------------------------------------------
# HTTPS

certFile=/home/ec2-user/dev/bin/cert.pem
keyFile=/home/ec2-user/dev/bin/key.pem


# ----------------------------------------------------------------------------
# Database connection details

dbName=nodepp
dbUser=nodepp
dbPassword=nodepp


# ----------------------------------------------------------------------------
# Setting this to 1 will add _t to the log file name and will cause
# engine to ignore security redirections (NPP_DOMAIN_ONLY and HSTS)
# to allow testing from localhost and without SSL.
# For details search for "Redirections table" in npp_eng_app.c.

test=1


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
ASYNCSvcProcesses|How many `npp_svc` processes to start|0
callHTTPTimeout|[CALL_HTTP](https://github.com/rekmus/nodepp/wiki/CALL_HTTP) timeout (ms)|1000
certChainFile|Certificate chain file when [HTTPS](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
certFile|Certificate file when [HTTPS](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
cipherList|Overwrites default cipher list for HTTPS|EECDH+ECDSA+AESGCM EECDH+aRSA+AESGCM EECDH+ECDSA+SHA384 EECDH+ECDSA+SHA256 EECDH+aRSA+SHA384 EECDH+aRSA+SHA256 EECDH+aRSA+RC4 EECDH EDH+aRSA RC4 !aNULL !eNULL !LOW !3DES !MD5 !EXP !PSK !SRP !DSS !RC4
dbHost|MySQL host name or address when [MYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
dbName|MySQL database name when [MYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
dbPassword|MySQL database password when [MYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
dbPort|MySQL port number when [MYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|0
dbUser|MySQL databse user name when [MYSQL](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
httpPort|HTTP port to listen to. Ovewrittable by a command line argument.|80
httpsPort|HTTPS port to listen to|443
IPBlackList|Blocked IP file name|
IPWhiteList|Whitelist file name. If present, only addresses from the list will be allowed to connect.|
keyFile|Private key file when [HTTPS](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is enabled|
logCombined|0 = Common Log Format, 1 = Combined Log Format|0
logLevel|Log level corresponding to [logging macros](https://github.com/rekmus/nodepp/wiki/Node++-functions-and-macros#logging): 0 = no log file, 1 = errors only, 2 = up to warnings, 3 = up to info, 4 = up to debug|3
logToStdout|Log to stdout instead of a file|0
test|When set to 1, there's a different behaviour when [DOMAINONLY](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) is set, blocked IP list is ignored, as well as Upgrade-Insecure-Requests, and there's `_t` attached to a log file name|0
usersRequireAccountActivation|Require user account activation via link emailed to user|0
watcherLogLevel|Log level for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|0
watcherLogToStdout|Log to stdout for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|0
watcherLogRestart|Log level for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher) if restart is performed|3
watcherStartCmd|Start command for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|sudo $NPP_DIR/bin/silgystart
watcherStopCmd|Stop command for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|sudo $NPP_DIR/bin/silgystop
watcherWait|Wait between stop and start (in seconds) for [npp_watcher](https://github.com/rekmus/nodepp/wiki/What-is-npp_watcher)|10
