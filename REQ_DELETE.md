### `bool REQ_DELETE`

### Description

Answers whether request method is DELETE.

### Returns

Returns *true* if request method is `DELETE`, otherwise *false*.

### Example
```source.c++
if ( REQ_DELETE && URI("api/v1/customer") )
    process_delete(ci);
```
