### `void CALL_ASYNC(const char *service, const char *data)`

### Description

Calls *service* defined in [silgy_services.cpp](https://github.com/silgy/silgy/blob/master/src/silgy_services.cpp) with default timeout (ASYNC_DEF_TIMEOUT, currently 30 seconds). When the response arrives or timeout passes, [app_async_done()](https://github.com/silgy/silgy#void-app_async_doneint-ci-const-char-service-const-char-data-int-err_code) will be called with the same *service*.

Timeout refers to the maximum time the engine will be waiting for a response, and not to the ASYNC_CALL itself, as it places request in the message queue opened in non-blocking mode and returns immediately.

### Returns

None. The result will be available as *err_code* in [app_async_done()](https://github.com/silgy/silgy#void-app_async_doneint-ci-const-char-service-const-char-data-int-err_code).

### Example
```source.c++
CALL_ASYNC("getCustomer", cust_id);
```

### Notes

Requires [ASYNC](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#async) compilation switch.