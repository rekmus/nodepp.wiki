`bool REQ_METHOD(const char *string)`

### Description

Compares request method with *string*.

### Return values

Returns *true* if request method matches *string*, otherwise *false*.

### Example
```source.c++
if ( REQ_METHOD("OPTIONS") )
    show_options(ci);
```
