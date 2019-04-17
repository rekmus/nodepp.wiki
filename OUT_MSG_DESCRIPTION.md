### `void OUT_MSG_DESCRIPTION(int code)`

### Description

Writes error code, category and description to output buffer.

### Returns

None

### Example
```source.c++
/* in silgy_app_main */

int ret=OK;

if ( REQ("login") )
{
    gen_page_login(ci);
}
else if ( REQ("do_login") )    /* via AJAX */
{
    ret = silgy_usr_login(ci);
    OUT_MSG_DESCRIPTION(ret);
}
```
