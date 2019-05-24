### `void CALL_ASYNC_NR(const char *service)`

### Description

Calls *service* defined in [silgy_services.cpp](https://github.com/silgy/silgy/blob/master/src/silgy_services.cpp). Response is not required.

[How Silgy ASYNC works](https://github.com/silgy/silgy/wiki/Silgy-ASYNC)

### Returns

None

### Example
```source.c++
CALL_ASYNC_NR("setCounter");
```

### Notes

Requires [ASYNC](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants) compilation switch.