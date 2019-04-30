`silgy_watcher` is a simple Silgy health checker.

We all care about our websites' reputation, and we want to make sure they're online always. Even expensive, reputable applications crash sometimes, or [get killed by the system](https://linux-mm.org/OOM_Killer). We may be on a vacation on some remote island, enjoying our time away from the screen. When our web app is for whatever reason dead, we want it to be gracefully restarted. `silgy_watcher` comes to the rescue.

## Linux

1. Compile `silgy_watcher` with `mw`.

1. `crontab -e` and add the command below:
```source.sh
SILGYDIR=<your SILGYDIR>

#-----------------------------------------------------------------------------
# min  hour day  month weekday command
#-----------------------------------------------------------------------------
# Silgy Watcher
  0,30 *    *    *     *       $SILGYDIR/bin/silgy_watcher
```
This way silgy_watcher will make a HTTP request every half an hour on the local port 80. If it can't connect or the response doesn't begin with `HTTP/1.1`, Silgy will be restarted. To be precise, two commands will be issued, defined as below:
```source.c++
#define STOP_COMMAND  "sudo $SILGYDIR/bin/silgystop"
#define START_COMMAND "sudo $SILGYDIR/bin/silgystart"
```

You can change these and a couple of other parameters in silgy.conf:

Parameter|Description|Default
-----|-----|-----
watcherLogLevel|Log level for [silgy_watcher](https://github.com/silgy/silgy/wiki/What-is-silgy_watcher)|0
watcherLogToStdout|Log to stdout for [silgy_watcher](https://github.com/silgy/silgy/wiki/What-is-silgy_watcher)|0
watcherLogRestart|Log level for [silgy_watcher](https://github.com/silgy/silgy/wiki/What-is-silgy_watcher) if restart is performed|3
watcherStartCmd|Start command for [silgy_watcher](https://github.com/silgy/silgy/wiki/What-is-silgy_watcher)|sudo $SILGYDIR/bin/silgystart
watcherStopCmd|Stop command for [silgy_watcher](https://github.com/silgy/silgy/wiki/What-is-silgy_watcher)|sudo $SILGYDIR/bin/silgystop
