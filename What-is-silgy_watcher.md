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
This way silgy_watcher will make a HTTP request every half an hour on the local HTTP port defined in silgy.conf (or 80 if not defined). If it can't connect or the response doesn't begin with `HTTP/1.1`, Silgy will be restarted.

## Parameters

There are a couple of parameters affecting silgy_watcher that you can add to silgy.conf:

Parameter|Description|Default
-----|-----|-----
watcherLogLevel|Log level|0
watcherLogToStdout|Log to stdout|0
watcherLogRestart|Log level if restart is performed|3
watcherStartCmd|Start command|sudo $SILGYDIR/bin/silgystart
watcherStopCmd|Stop command|sudo $SILGYDIR/bin/silgystop
watcherWait|Wait between stop and start (in seconds)|10
