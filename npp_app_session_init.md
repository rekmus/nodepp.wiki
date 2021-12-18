### `bool npp_app_session_init(int ci)`

### Description

Called when new anonymous user session starts.

Learn about [sessions in Node++](https://github.com/rekmus/nodepp/wiki/Sessions-in-Node++).

### Returns

*true* if everything OK. Returning *false* will cause the session to be closed and [npp_app_session_done()](https://github.com/rekmus/nodepp/wiki/npp_app_session_done) will be called. Response status will be set to 500.

### Example
```source.c++
```
