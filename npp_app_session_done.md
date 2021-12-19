### `void npp_app_session_done(int ci)`

### Description

Called when closing anonymous user session.

After calling this function the session memory will be zero-ed, so there's no need to clear user session members here.

There's no guarantee that *ci* indicates the actual connection, as it may be called well after user agent had disconnected (as timeouted session). It's provided only for a convenience, to be able to use usual macros accessing session data, mainly [SESSION](https://github.com/rekmus/nodepp/wiki/SESSION) and [SESSION_DATA](https://github.com/rekmus/nodepp/wiki/SESSION_DATA).

Learn about [sessions in Node++](https://github.com/rekmus/nodepp/wiki/Sessions-in-Node++).

### Returns

None

### Example
```source.c++
```
