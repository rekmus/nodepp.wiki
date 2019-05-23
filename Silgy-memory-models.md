macro|max connections|max user sessions|OUT_BUFSIZE (kB)|Approx. Silgy Hello World footprint (MB)
-----| ---:| ---:| ---:| ---:
MEM_TINY|10|5|64|7
MEM_SMALL (default)|20|10|128|19
MEM_MEDIUM|200|100|256|71
MEM_LARGE|1000|500|256|287
MEM_XLARGE|5000|2500|256|1366
MEM_XXLARGE|10000|5000|256|>2000
MEM_XXXLARGE|20000|10000|256|

When all the connections or sessions are taken, the next request will receive status 503.

Note 1. On Windows or when using FD_MON_SELECT, max connections will be reduced to FD_SETSIZE-2.

Note 2. Memory requirements heavily depend on your application profile, particularily on how much data you want to store in each user session. Current memory usage is printed at the beginning and at the end of each log file, like this:
```
Memory: 13 216 kB (12.91 MB / 0.01 GB)
```

Note 3. MEM_XXLARGE and MEM_XXXLARGE will require 64-bit compilation to be able to allocate required memory.
