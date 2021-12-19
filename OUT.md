### `void OUT(const char *string[, ...])`

### Description

Writes *string* to output buffer. Optionally it takes additional arguments, as per [printf function family specification](https://en.wikipedia.org/wiki/Printf_format_string).  

Initially output buffers are of NPP_OUT_BUFSIZE size ([memory model](https://github.com/rekmus/nodepp/wiki/Node++-memory-models)-dependent) and they may or may not be resized if necessary, depending on OUTxxx [compilation switch](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants).

### Returns

None

### Example
```source.c++
// start HTML
OUT("<!DOCTYPE html>");
// display basket information
OUT("<p>You have %d items in your basket.</p>", items);
// return API call response
OUT(JSON_TO_STRING(&res));
```
