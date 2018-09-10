### `void CALL_ASYNC_TM(const char *service, const char *data, int timeout)`

### Description

Calls *service* defined in [silgy_services.cpp](https://github.com/silgy/silgy/blob/master/src/silgy_services.cpp) with non-default timeout. *timeout* is in seconds. When the response arrives or timeout passes, [app_async_done()](https://github.com/silgy/silgy#void-app_async_doneint-ci-const-char-service-const-char-data-int-err_code) will be called with the same *service*. If timeout is < 1 or > ASYNC_MAX_TIMEOUT (currently 1800 seconds), it is set to ASYNC_MAX_TIMEOUT.

Timeout refers to the maximum time the engine will be waiting for a response, and not to the ASYNC_CALL itself, as it places request in the message queue opened in non-blocking mode and returns immediately.

### Returns

None. The result will be available as *err_code* in [app_async_done()](https://github.com/silgy/silgy#void-app_async_doneint-ci-const-char-service-const-char-data-int-err_code).

### Example
```source.c++
CALL_ASYNC_TM("getCustomer", cust_id, 10);
```

### Notes

Requires [ASYNC](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#async) compilation switch.