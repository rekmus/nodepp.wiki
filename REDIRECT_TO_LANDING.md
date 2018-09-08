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
        gen_login_page(ci);
}
else if ( REQ("logout") )
{
    silgy_usr_logout(ci);
    REDIRECT_TO_LANDING;
}
```
