### `bool REQ_MOB`

### Description

Answers whether request comes from mobile user agent. Mutually exclusive with [REQ_DSK](https://github.com/rekmus/nodepp/wiki/REQ_DSK) and [REQ_TAB](https://github.com/rekmus/nodepp/wiki/REQ_TAB).

### Returns

Returns *true* if request is from mobile, otherwise *false*.

### Example
```source.c++
// serve different CSS, depending on user agent
OUT("<link rel=\"stylesheet\" type=\"text/css\" href=\"%s.css\">", REQ_MOB?"mob":"dsk");

if ( REQ_MOB )
    OUT("<meta name=\"viewport\" content=\"width=device-width\">");
```
