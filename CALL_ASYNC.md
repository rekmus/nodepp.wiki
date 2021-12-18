### `void CALL_ASYNC(const char *service)`

### Description

Calls *service* defined in [npp_svc.cpp](https://github.com/rekmus/nodepp/blob/master/src/npp_svc.cpp) with default timeout (NPP_ASYNC_DEF_TIMEOUT, currently 60 seconds).

Timeout refers to the maximum time the engine will be waiting for a response, and not to the CALL_ASYNC itself, as it places request in the message queue opened in non-blocking mode and returns immediately.

[How Node++ ASYNC works](https://github.com/rekmus/nodepp/wiki/Node++-ASYNC)

### Returns

None

### Example
```source.c++
CALL_ASYNC("getCustomer");
```

### Notes

Requires [NPP_ASYNC](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) compilation switch.