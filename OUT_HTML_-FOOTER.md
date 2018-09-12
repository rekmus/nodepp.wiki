### `void OUT_HTML_ FOOTER`

### Description

NOTE: there shouldn't be a space between HTML_ and FOOTER but it's a GitHub Wiki bug that would cause this page to be attached to every Wiki page!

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
