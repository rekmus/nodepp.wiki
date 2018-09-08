### `bool URI(const char *string)`

### Description

Compares request URI with *string*. Excludes leading `/`.

### Return values

Returns *true* if request URI matches *string*, otherwise *false*.

### Example
```source.c++
if ( URI("temp/document.pdf") )
    send_pdf(ci);
```
