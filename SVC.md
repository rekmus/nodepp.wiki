### `bool SVC(const char *string)`

### Description

For use in npp_svc_main(). Compares service name with *string*.

### Returns

Returns *true* if service matches *string*, otherwise *false*.

### Example
```source.c++
void npp_svc_main(int ci)
{
    if ( SVC("getCustomer") )
        getCustomer(ci);
    else if ( SVC("getAccounts") )
        getAccounts(ci);
}
```