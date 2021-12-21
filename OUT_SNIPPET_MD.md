### `void OUT_SNIPPET_MD(const char *name)`

### Description

Parses snippet (that is, file from `snippets` directory) as Markdown and writes the result to the output buffer. It is a hybrid solution, allowing mixed – partly rendered, partly static – content in one server response.

### Returns

None

### Example
```source.c++
void render_about(int ci)
{
    header(ci);   // dynamically render header
    OUT_SNIPPET_MD("about.md");  // static part
    footer(ci);   // dynamically render footer
}
```
