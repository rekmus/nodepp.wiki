### `void OUT_SNIPPET(const char *name)`

### Description

Writes snippet, that is content read from the file in `snippets` directory, to output buffer. It is a hybrid solution, allowing mixed – partly rendered, partly static – content in one server response.

### Returns

None

### Example
```source.c++
void render_about(int ci)
{
    header(ci);   // dynamically render header
    OUT_SNIPPET("about.html");  // static part
    footer(ci);   // dynamically render footer
}
```
