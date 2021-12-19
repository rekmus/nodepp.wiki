### `void OUT_HTML_HEADER`

### Description

Writes standard HTML header to output buffer.

### Returns

None

### Example
```source.c++
OUT_HTML_HEADER;
OUT("<h1>%s</h1>", NPP_APP_NAME);
OUT("<h2>Welcome to my web app!</h2>");
OUT_HTML_FOOTER;
```
