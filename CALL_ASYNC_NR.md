### `void CALL_ASYNC_NR(const char *service, const char *data)`

### Description

Calls *service*. Response is not required.

### Returns

None

### Example
```source.c++
CALL_ASYNC_NR("setCounter", counter);
```