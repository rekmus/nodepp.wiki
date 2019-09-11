macro|max connections|max user sessions|OUT_BUFSIZE (kB)|Silgy Hello World footprint
-----| ---:| ---:| ---:| ---:
MEM_TINY|10|5|64|6 MB
MEM_SMALL (default)|20|10|128|19 MB
MEM_MEDIUM|200|100|256|70 MB
MEM_LARGE|1000|500|256|286 MB
MEM_XLARGE|5000|2500|256|1.33 GB
MEM_XXLARGE|10000|5000|256|2.65 GB
MEM_XXXLARGE|20000|10000|256|5.29 GB
MEM_XXXXLARGE|50000|25000|256|13.20 GB

When all the connections or sessions are taken, the next request will receive status 503.

Memory requirements heavily depend on your application profile, particularily on how much data you want to store in each user session. Current memory usage is printed at the beginning and at the end of each log file, like this:
```
Memory: 13 216 kB (12.91 MB / 0.01 GB)
```

When the output buffer needs to be reallocated, it's not reduced afterwards. Hence – if rendered output happens to exceed OUT_BUFSIZE – the memory HWM (high water mark) may keep growing. You can prevent this by defining [OUTCHECK](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants) or [OUTFAST](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants).

MEM_XXLARGE and MEM_XXXLARGE will require 64-bit compilation to be able to allocate required memory.

On Windows or when using FD_MON_SELECT, max connections will be reduced to FD_SETSIZE-2.
