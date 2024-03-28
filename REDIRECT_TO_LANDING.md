### `void REDIRECT_TO_LANDING`

### Description

Redirects browser to landing page.

### Returns

None

### Example
```source.c++
if ( REQ("login") )
{
    if ( LOGGED )
        RES_LOCATION("dashboard");
    else
        render_login();
}
else if ( REQ("logout") )
{
    npp_usr_logout();
    REDIRECT_TO_LANDING;
}
```
