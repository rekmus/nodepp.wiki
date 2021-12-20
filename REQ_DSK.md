### `bool REQ_DSK`

### Description

Answers whether request comes from desktop user agent. Mutually exclusive with [REQ_MOB](https://github.com/rekmus/nodepp/wiki/REQ_MOB) and [REQ_TAB](https://github.com/rekmus/nodepp/wiki/REQ_TAB).

### Returns

Returns *true* if request is from desktop, otherwise *false*.

### Example
```source.c++
// serve different CSS, depending on user agent
OUT("<link rel=\"stylesheet\" type=\"text/css\" href=\"%s.css\">", REQ_MOB?"mob":"dsk");
```
