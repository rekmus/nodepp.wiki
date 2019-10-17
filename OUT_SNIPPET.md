### `void OUT_SNIPPET(const char *name)`

### Description

Writes snippet, that is content read from the file in `snippets` directory, to output buffer. It is a hybrid solution, allowing mixed – partly rendered, partly static – content in one server response.

Initially output buffers are of OUT_BUFSIZE size ([memory model](https://github.com/silgy/silgy/wiki/Silgy-memory-models)-dependent) and they may or may not be resized if necessary, depending on OUTxxx [compilation switch](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants).

### Returns

None

### Example
```source.c++
void render_about(int ci)
{
    header(ci);   // render header
    OUT_SNIPPET("about.html");  // static part
    footer(ci);   // render footer
}
```
