### `bool JSON_GET_INT(JSON *json, const char *name, int *retval)`

### Description

Retrieves integer value from JSON object.

### Returns

TRUE if element has been found, otherwise FALSE.

### Example
```source.c++
JSON json={0};

if ( !JSON_FROM_STRING(&json, some_string) )
    OUT("some_string is not a JSON");
else
{
    int value;

    if ( !JSON_GET_INT(&json, "age", &value) )
        OUT("Couldn't get age");
    else
        OUT("<p>Age: %d</p>", value);
}
```
