### `void silgy_app_continue(int ci, const char *data)`

### Description

Called after [CALL_ASYNC()](https://github.com/silgy/silgy/wiki/CALL_ASYNC) when response has been received from the silgy_svc process. *data* is the data returned from the async service. silgy_app_continue is the last stop before building HTTP response header and writing response back to user agent.

### Returns

None

### Example
```source.c++
```

### Notes

Requires [ASYNC](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#async) compilation switch.