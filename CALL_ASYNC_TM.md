### `void CALL_ASYNC_TM(const char *service, int timeout)`

### Description

Calls *service* defined in [silgy_svc.cpp](https://github.com/silgy/silgy/blob/master/src/silgy_svc.cpp) with non-default timeout. *timeout* is in seconds.

Timeout refers to the maximum time the engine will be waiting for a response, and not to the ASYNC_CALL itself, as it places request in the message queue opened in non-blocking mode and returns immediately.

[How Silgy ASYNC works](https://github.com/silgy/silgy/wiki/Silgy-ASYNC)

### Returns

None

### Example
```source.c++
CALL_ASYNC_TM("getCustomer", 120);
```

### Notes

Requires [ASYNC](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants) compilation switch.