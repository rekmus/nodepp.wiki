### `bool JSON_GET_INT_A(JSON *json, int index, int *retval)`

### Description

Retrieves integer value from JSON array.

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

    for ( int i=0; i<JSON_COUNT(&json); ++i )
    {
        if ( !JSON_GET_INT_A(&json, i, &value) )
            OUT("Couldn't get %d-th value", i);
        else
            OUT("<p>%d-th age: %d</p>", i, value);
    }
}
```
