### `void OUT_HTML_FOOTER`

### Description

Writes standard HTML footer to output buffer. It's just a closing `body` tag and closing `html` tag, equivalent of:

```source.c++
OUT("</body>");
OUT("</html>");
```

### Returns

None

### Example
```source.c++
OUT_HTML_HEADER;
OUT("<h1>%s</h1>", APP_WEBSITE);
OUT("<h2>Welcome to my web app!</h2>");
OUT_HTML_FOOTER;
```
