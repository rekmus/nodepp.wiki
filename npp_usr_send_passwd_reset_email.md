### `int npp_usr_send_passwd_reset_email()`

### Description

Sends password reset link to the user.

npp_usr_xxx functions directly read the query string / payload data.

Request must contain the following parameters:

* email

### Returns

Returns OK or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_EMAIL_FORMAT
* ERR_INT_SERVER_ERROR

### Example
```source.c++
void npp_app_main()
{
    // ...

    else if ( REQ("forgot") )
    {
        // show forgot password form with action="do_forgot"

        render_forgot();
    }
    else if ( REQ("do_forgot") && REQ_POST )
    {
        ret = npp_usr_send_passwd_reset_email();

        if ( ret == OK )
            RES_LOCATION("/forgot?msg=%d", MSG_REQUEST_SENT);
        else
            RES_LOCATION("/forgot?msg=%d", ret);
    }
}
```

### Notes

Requires [NPP_USERS](https://github.com/rekmus/nodepp/wiki/USERS-Module) compilation switch.
