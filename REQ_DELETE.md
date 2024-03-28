### `bool REQ_DELETE`

### Description

Answers whether request method is DELETE.

### Returns

Returns *true* if request method is `DELETE`, otherwise *false*.

### Example
```source.c++
if ( URI("api/v1/customer") )
{
    if ( REQ_GET )
        customer_get();
    else if ( REQ_POST )
        customer_add();
    else if ( REQ_PUT )
        customer_update();
    else if ( REQ_DELETE )
        customer_delete();
    else  /* method not allowed */
        RES_STATUS(405);
}
```
