Silgy provides a simple RESTful calls facility. There is a couple of macros:

### bool CALL_REST(void \*req, void \*res, const char \*method, const char \*url)

### bool CALL_REST_RAW(void \*req, void \*res, const char \*method, const char \*url)

The difference between these two is that REST_CALL automatically makes a conversion between Silgy internal JSON type and string and back, whereas CALL_REST_RAW takes request string and sends it plain, same for the response.

Return value: TRUE if full response content was read successfully, otherwise FALSE.

### REST_HEADER_SET(const char \*key, const char \*value)

Add or overwrite a header.

### REST_HEADER_UNSET(const char \*key)

Remove a header.

### REST_HEADERS_RESET

Remove all REST headers.

## JSON handling

### char \*JSON_TO_STRING(JSON json)
### char \*JSON_TO_STRING_PRETTY(JSON json)

Return internal JSON record as a string.

### char \*JSON_FROM_STRING(JSON json, const char \*src)

Save JSON string as an internal Silgy JSON object.

### JSON_ADD_STR(JSON json, const char \*name, const char \*src)

Add string to JSON record.

### JSON_ADD_INT(JSON json, const char \*name, long value)

Add integer to JSON record.

### JSON_ADD_FLOAT(JSON json, const char \*name, double value)

Add long float to JSON record.

### JSON_ADD_BOOL(JSON json, const char \*name, bool value)

Add bool to JSON record.

### JSON_ADD_RECORD(JSON json, const char \*name, JSON rec)

Add JSON record to JSON record.

### JSON_ADD_ARRAY(JSON json, const char \*name, JSON rec)

Add array to JSON record.

### char \*JSON_GET_STR(JSON json, const char \*name)

Return string from JSON record. If *name* is of different type (i.e. integer) then string representation will be returned.

### long JSON_GET_INT(JSON json, const char \*name)

Return integer from JSON record.

### double JSON_GET_FLOAT(JSON json, const char \*name)

Return long float from JSON record.

### bool JSON_GET_BOOL(JSON json, const char \*name)

Return bool from JSON record.

### JSON_GET_RECORD(JSON json, const char \*name, JSON rec)

Return JSON record from JSON record.

### JSON_GET_ARRAY(JSON json, const char \*name, JSON rec)

Return array from JSON record.

## Example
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
    JSON owner={0};
    JSON_GET_RECORD(json_res, "owner", owner);
    OUT("<p>Owner's name: %s</p>", JSON_GET_STR(owner, "name"));
}
else
{
    OUT("<p>Something went wrong</p>");
}
```

## Note
CALL_REST and most of JSON_\* macros have two versions:

* By default they add ampersand to JSON arguments to make coding easier — the code may then look like in the above example.
* If [JSON_NO_AUTO_AMPERSANDS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#json_no_auto_ampersands) compilation option is set, ampersands are not added, which may be preferred for seasoned C coders and/or there is frequent JSON arguments passing to functions.

## Limits
1. CALL_REST may block for up to *RESTTimeout* (in milliseconds). If not set, then CALL_REST_DEFAULT_TIMEOUT is used, which is currently 1000 ms. I tested calls to the other side of the world via my mobile data connection from the train running through the woods in Poland and this timeout worked just fine. Depending on your infrastructure you may want to tweak this parameter. For example, tested between servers within the same AWS region and with Silgy server on the other side, first connection took about 2 ms, then subsequent CALL_REST calls were about 1.5 ms each. However, when dealing with any external resources beyond your control, you may want to move such calls to the async service processes.

2. Maximum JSON string length is JSON_BUFSIZE-1, which is currently 32 kB.

3. Maximum JSON elements in one JSON structure is JSON_MAX_ELEMS, currently 50.

4. Maximum JSON nesting levels is JSON_MAX_LEVELS, currently set to 4.

5. There is JSON_POOL_SIZE (currently 100) for JSON sub-records internal storage.

All the above can be in/de-creased, depending on your needs and available memory.
