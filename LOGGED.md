﻿﻿### `bool LOGGED`

### Description

Tells whether session linked to the current connection is upgraded to *logged in*.

See [Sessions in Silgy](https://github.com/silgy/silgy/wiki/Sessions-in-Silgy).

### Returns

*true* if current session is *logged in*, otherwise *false*.

### Example
```source.c++
if ( LOGGED )
    dashboard(ci);
else
    landing_page(ci);
```
