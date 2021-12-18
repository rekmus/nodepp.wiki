### `void CALL_ASYNC_NR(const char *service)`

### Description

Calls *service* defined in [npp_svc.cpp](https://github.com/rekmus/nodepp/blob/master/src/npp_svc.cpp). Response is not required.

[How Node++ ASYNC works](https://github.com/rekmus/nodepp/wiki/Node++-ASYNC)

### Returns

None

### Example
```source.c++
CALL_ASYNC_NR("setCounter");
```

### Notes

Requires [NPP_ASYNC](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants) compilation switch.