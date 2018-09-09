### `void CALL_ASYNC_NR(const char *service, const char *data)`

### Description

Calls *service* defined in [silgy_services.cpp](https://github.com/silgy/silgy/blob/master/src/silgy_services.cpp). Response is not required.

### Returns

None

### Example
```source.c++
CALL_ASYNC_NR("setCounter", counter);
```

### Notes

Requires [ASYNC](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#async) compilation switch.