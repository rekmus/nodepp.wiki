### `void silgy_safe_copy(char *dst, const char *src, size_t dst_len)`
### `void COPY(char *dst, const char *src, size_t dst_len)`

### Description

Copies NULL-terminated *src* to *dst*, respecting destination size (*dst_len*) and UTF-8 sequences. *dst_len* needs to be actual string length and *dst* buffer should provide an extra character for trailing '\0'. Function appends terminating '\0' to the end of *dst*.

### Returns

None

### Example
```source.c++
```

### Notes
