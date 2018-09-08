### `bool HOST(const char *string)`

### Description

Compares request Host with *string*. Case is ignored.

### Returns

Returns *true* if request method matches *string*, otherwise *false*.

### Example
```source.c++
if ( HOST("example.com") )
    process_example(ci);
```
