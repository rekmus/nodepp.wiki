### `bool REQ_TAB`

### Description

Answers whether request comes from tablet user agent. Mutually exclusive with [REQ_DSK](https://github.com/rekmus/nodepp/wiki/REQ_DSK) and [REQ_MOB](https://github.com/rekmus/nodepp/wiki/REQ_MOB).

### Returns

Returns *true* if request is from desktop, otherwise *false*.

### Example
```source.c++
// serve different CSS, depending on user agent
OUT("<link rel=\"stylesheet\" type=\"text/css\" href=\"%s.css\">", REQ_MOB?"mob":"dsk");
```
