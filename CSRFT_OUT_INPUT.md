### `void CSRFT_OUT_INPUT`
### `void OUT_CSRFT`

### Description

Appends hidden input with user session's current CSRF token to a form.

### Returns

None

### Example
```source.c++
/* --------------------------------------------------------------------------
   Show My Account form
-------------------------------------------------------------------------- */
void myacc_form(int ci)
{
    CSFRT_REFRESH;

    // ...

    OUT("<form action=\"save_myacc\" method=\"POST\">");
    OUT_CSRFT;
    OUT("<input name=\"name\">");
    OUT("<input name=\"passwd\" type=\"password\">");
    // ...
    OUT("</form>");

    // ...
}


/* --------------------------------------------------------------------------
   APP main
-------------------------------------------------------------------------- */
void silgy_app_main(int ci)
{
    // ...

    else if ( REQ("myacc") )
    {
        myacc_form(ci);
    }
    else if ( REQ("save_myacc") )
    {
        if ( CSRFT_OK )
        {
            ret = silgy_usr_save_account(ci);
        }
        else
        {
            WAR("CSRFT validation failed");
            ret = ERR_INVALID_REQUEST;
        }

        if ( ret == OK )
            RES_LOCATION("myacc?msg=%d", MSG_CHANGES_SAVED);
        else if ( ret == MSG_ACCOUNT_DELETED )
            RES_LOCATION("farewell");
        else    // error
            RES_LOCATION("myacc?msg=%d", ret);
    }

    // ...
}
```
