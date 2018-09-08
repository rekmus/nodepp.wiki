### `void RES_CONTENT_DISPOSITION(const char *string[, ...])`

### Description

Adds Content-Disposition to response header.

### Returns

None

### Example
```source.c++
RES_CONTENT_DISPOSITION("attachment; filename=\"%s.csv\"", doc_name);
```
