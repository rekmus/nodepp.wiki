Silgy provides a simple RESTful calls facility. There is a couple of macros:

## bool CALL_REST(void \*req, void \*res, const char \*method, const char \*url)

## bool CALL_REST_RAW(void \*req, void \*res, const char \*method, const char \*url)

The difference between these two is that REST_CALL automatically does a conversion between Silgy internal JSON type and string and back, whereas CALL_REST_RAW takes request string and sends it plain.

## REST_HEADER_SET(const char \*key, const char \*value)

Add or overwrite a header.

## REST_HEADER_UNSET(const char \*key)

Remove a header.

## REST_HEADERS_RESET

Remove all REST headers.