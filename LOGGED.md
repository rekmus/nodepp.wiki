### `bool LOGGED`

### Description

Tells whether session linked to the current connection is upgraded to *logged in* (authenticated).

See [Sessions in Node++](https://github.com/rekmus/nodepp/wiki/Sessions-in-Node++).

### Returns

*true* if current session is *logged in*, otherwise *false*.

### Example
```source.c++
if ( LOGGED )
    dashboard(ci);
else
    landing_page(ci);
```
