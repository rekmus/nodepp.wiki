### `void CALL_ASYNC(const char *service, const char *data)`

### Description

Calls *service* defined in [silgy_svc.cpp](https://github.com/silgy/silgy/blob/master/src/silgy_svc.cpp) with default timeout (ASYNC_DEF_TIMEOUT, currently 30 seconds). When the response arrives or timeout passes, [silgy_app_continue()](https://github.com/silgy/silgy/wiki/silgy_app_continue) will be called with the same *service* ‒ to be checked with [SVC](https://github.com/silgy/silgy/wiki/SVC).

Timeout refers to the maximum time the engine will be waiting for a response, and not to the CALL_ASYNC itself, as it places request in the message queue opened in non-blocking mode and returns immediately.

### Returns

None. The result will be available as [ASYNC_ERR_CODE](https://github.com/silgy/silgy/wiki/ASYNC_ERR_CODE) in [silgy_app_continue()](https://github.com/silgy/silgy/wiki/silgy_app_continue).

### Example
```source.c++
CALL_ASYNC("getCustomer", cust_id);
```

### Notes

Requires [ASYNC](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#async) compilation switch.