### `void CALL_ASYNC_EX(const char *service, const char *data)`

### Description

Calls *service* defined in [silgy_svc.cpp](https://github.com/silgy/silgy/blob/master/src/silgy_svc.cpp).

Timeout refers to the maximum time the engine will be waiting for a response, and not to the CALL_ASYNC_EX itself, as it places request in the message queue opened in non-blocking mode and returns immediately.

### Returns

None

### Example
```source.c++
CALL_ASYNC("getCustomer", cust_id);
```

### Notes

Requires [ASYNC](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants) compilation switch.