### `void RES_DONT_CACHE`

### Description

Prevents response from being cached by browser. It adds following field to response header:

`Cache-Control: private, must-revalidate, no-store, no-cache, max-age=0`

### Returns

None

### Example
```source.c++
```
