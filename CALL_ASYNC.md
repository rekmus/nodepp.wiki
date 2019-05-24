### `void CALL_ASYNC(const char *service)`

### Description

Calls *service* defined in [silgy_svc.cpp](https://github.com/silgy/silgy/blob/master/src/silgy_svc.cpp) with default timeout (ASYNC_DEF_TIMEOUT, currently 60 seconds).

Timeout refers to the maximum time the engine will be waiting for a response, and not to the CALL_ASYNC itself, as it places request in the message queue opened in non-blocking mode and returns immediately.

[How Silgy ASYNC works](https://github.com/silgy/silgy/wiki/Silgy-ASYNC)

### Returns

None

### Example
```source.c++
CALL_ASYNC("getCustomer");
```

### Notes

Requires [ASYNC](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants) compilation switch.