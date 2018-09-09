### `bool S(const char *string)`

### Description

For use in [app_async_done()](https://github.com/silgy/silgy#void-app_async_doneint-ci-const-char-service-const-char-data-int-err_code). Compares service name with *string*.

### Returns

Returns *true* if service matches *string*, otherwise *false*.

### Example
```source.c++
void app_async_done(int ci, const char *service, const char *data, int err_code)
{
    if ( S("getCustomer") )
    {
        if ( err_code == ERR_ASYNC_TIMEOUT )
        {
            WAR("getCustomer timeout-ed");
            OUT("<p>There was no response from getCustomer service</p>");
        }
        else if ( err_code == OK )
        {
            OUT("<p>Customer data: %s</p>", data);
        }

        OUT_HTML_FOOTER;
    }
}
```