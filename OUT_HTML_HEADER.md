### `void OUT_HTML_HEADER`

### Description

Writes standard HTML header to output buffer.

### Returns

None

### Example
```source.c++
OUT_HTML_HEADER;
OUT("<h1>%s</h1>", APP_WEBSITE);
OUT("<h2>Welcome to my web app!</h2>");
OUT_HTML_FOOTER;
```
