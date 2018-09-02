`bool REQ(const char *string)`

### Description

Compares the first part of request URI with *string*. 'First part' means everything until **/** or **?**, for example:  
URI|Catched by
----|----
`/calc?first=2&second=3`|REQ("calc")
`/customers/123`|REQ("customers")
`/about.html`|REQ("about.html")

### Return values

Returns *true* if first part of request URI matches *string*, otherwise *false*.

### Example:  
```source.c++
if ( REQ("calc") )
    process_calc(ci);
```
