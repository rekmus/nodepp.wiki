### `void npp_usr_logout()`

### Description

Logs user out.

### Returns

None

### Example
```source.c++
void npp_app_main()
{
    // ...

    else if ( REQ("logout") )
    {
        npp_usr_logout();
        REDIRECT_TO_LANDING;
    }
}
```

### Notes

Requires [NPP_USERS](https://github.com/rekmus/nodepp/wiki/USERS-Module) compilation switch.
