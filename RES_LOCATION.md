### `void RES_LOCATION(const char *string, ...)`

### Description

Sets response Location to *string* and changes its status to 303.

### Returns

None

### Example
```source.c++
if ( REQ("login") )
{
    if ( LOGGED )
        RES_LOCATION("dashboard");
    else
        render_login(ci);
}
else if ( REQ("logout") )
{
    npp_usr_logout(ci);
    REDIRECT_TO_LANDING;
}
```
