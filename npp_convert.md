### `char *npp_convert(char *src, const char *cp_from, const char *cp_to)`

### Description

Converts NULL-terminated *src* from *cp_from* to *cp_to* using [iconv](https://en.wikipedia.org/wiki/Iconv) library. Maximum destination length, including terminating NULL can be 1024 bytes.

### Returns

Returns pointer to converted, zero-terminated static string.

### Example
```source.c++
// convert UTF-8 string to plain ASCII
char plain[1024];
strcpy(plain, npp_convert(string, "UTF-8", "ASCII//TRANSLIT"));
```

### Notes

Requires [NPP_ICONV](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) compilation switch.