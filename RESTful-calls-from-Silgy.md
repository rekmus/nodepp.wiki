Silgy provides a simple RESTful calls facility. There is a couple of macros:

### bool CALL_REST(void \*req, void \*res, const char \*method, const char \*url)

### bool CALL_REST_RAW(void \*req, void \*res, const char \*method, const char \*url)

The difference between these two is that REST_CALL automatically does a conversion between Silgy internal JSON type and string and back, whereas CALL_REST_RAW takes request string and sends it plain.

### REST_HEADER_SET(const char \*key, const char \*value)

Add or overwrite a header.

### REST_HEADER_UNSET(const char \*key)

Remove a header.

### REST_HEADERS_RESET

Remove all REST headers.

## Sample code
```source.c++
    REST_HEADERS_RESET;

    REST_HEADER_SET("apiConsumerId", "123456789");
    REST_HEADER_SET("Authorization", "Bearer v2-6998a852-1521-4745-a1f3-e55341092e9f");

    JSON json_req={0};
    JSON json_res={0};

    JSON_ADD_STR(json_req, "accountNo", "987654321");

    if ( CALL_REST(json_req, json_res, "POST", "example.com:8888/api/v1.0/accounts/v1.0/getAccount") )
    {
        OUT("<p>Got response</p>");
        OUT("<p style=\"font-family:monospace; font-size:10pt; white-space:pre;\">%s</p>", JSON_TO_STRING_PRETTY(json_res));
    }
    else
    {
        OUT("<p>Something went wrong</p>");
    }
```
