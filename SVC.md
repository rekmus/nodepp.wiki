### `bool SVC(const char *string)`

### Description

For use in npp_svc_main(). Compares service name with *string*.

### Returns

Returns *true* if service matches *string*, otherwise *false*.

### Example
```source.c++
void npp_svc_main()
{
    if ( SVC("getCustomer") )
        getCustomer();
    else if ( SVC("getAccounts") )
        getAccounts();
}
```