### `void OUT(const char *string[, ...])`

### Description

Writes *string* to output buffer. Optionally it takes additional arguments, as per [printf function family specification](https://en.wikipedia.org/wiki/Printf_format_string).  

### Returns

None

### Example
```source.c++
OUT("<!DOCTYPE html>");
OUT("<p>There are %d records in the table.</p>", records);
```
