### `void OUT(const char *string[, ...])`

### Description

Writes *string* to output buffer. Optionally it takes additional arguments, as per [printf function family specification](https://en.wikipedia.org/wiki/Printf_format_string).  

### Returns

None

### Example
```source.c++
// start HTML
OUT("<!DOCTYPE html>");
// display basket information
OUT("<p>You have %d items in your basket.</p>", items);
// return API call response
OUT(JSON_TO_STRING(res));
```
