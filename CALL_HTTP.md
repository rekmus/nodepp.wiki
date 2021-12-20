### `bool CALL_HTTP(void *req, void *res, const char *method, const char *url)`

### Description

Makes HTTP request. *req* and *res* are plain char\* pointers. CALL_HTTP can block for up to *callHTTPTimeout* milliseconds. If not set, CALL_HTTP_DEFAULT_TIMEOUT is used, which is currently 10000 ms.

For more information see [RESTful calls from Node++](https://github.com/rekmus/nodepp/wiki/RESTful-calls-from-Node++).

### Returns

*true* if the full response content was read successfully, otherwise *false*. *res* will contain a NULL-terminated string with response body.

### Example
```source.c++
CALL_HTTP_HEADERS_RESET;

CALL_HTTP_HEADER_SET("apiConsumerId", "123456789");
CALL_HTTP_HEADER_SET("Authorization", "Bearer v2-6998a852-1521-4745-a1f3-e55341092e9f");

char req[]="";
char res[CALL_HTTP_MAX_RESPONSE_LEN];

if ( !CALL_HTTP(req, res, "GET", "example.com:8888/api/v1.0/accounts/v1.0/getAccount") )
{
    // TCP level error, i.e. couldn't connect to the remote host
    ERR("Couldn't connect to example.com");
    OUT("Couldn't connect to example.com");
    return ERR_REMOTE_CALL;
}
else if ( !CALL_HTTP_STATUS_OK )
{
    // HTTP level error
    WAR("getAccount status %d", CALL_HTTP_STATUS);
    OUT("<p style=\"font-family:monospace; white-space:pre;\">%s</p>", res);
    return ERR_REMOTE_CALL_STATUS;
}

// OK

OUT("<p>Got response</p>");
OUT("<p style=\"font-family:monospace; white-space:pre;\">%s</p>", res);
```
