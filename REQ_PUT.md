### `bool REQ_PUT`

### Description

Answers whether request method is PUT.

### Returns

Returns *true* if request method is `PUT`, otherwise *false*.

### Example
```source.c++
if ( URI("api/v1/customer") )
{
    if ( REQ_GET )
        customer_get(ci);
    else if ( REQ_POST )
        customer_add(ci);
    else if ( REQ_PUT )
        customer_update(ci);
    else if ( REQ_DELETE )
        customer_delete(ci);
    else  /* method not allowed */
        RES_STATUS(405);
}
```
