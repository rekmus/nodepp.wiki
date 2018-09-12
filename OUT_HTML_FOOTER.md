### `void OUT_HTML_ FOOTER`

### Description

Writes standard HTML footer to output buffer. That is, the closing `body` and `html` tags.

### Returns

None

### Example
```source.c++
OUT_HTML_HEADER;
OUT("<h1>%s</h1>", APP_WEBSITE);
OUT("<h2>Welcome to my web app!</h2>");
OUT_HTML_ FOOTER;
```
