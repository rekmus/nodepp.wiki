### `char *REQ_DATA`

### Description

Request payload.

### Returns

Returns NULL-terminated string containing request payload.

### Example
```source.c++
int app_process_req(int ci)
{
    // API Gateway

    if ( REQ_POST && REQ("authorize") )
        CALL_ASYNC("authorize", REQ_DATA);
    else if ( REQ_POST && REQ("token") )
        CALL_ASYNC("token", REQ_DATA);
    else if ( REQ_POST && REQ("getAccounts") )
        CALL_ASYNC("getAccounts", REQ_DATA);
    else if ( REQ_POST && REQ("getTransactionDetails") )
        CALL_ASYNC("getTransactionDetails", REQ_DATA);
    else
        OUT("{errorCode: -1,errorMessage: \"This service does not exist here\"}");

    return OK;
}

```
