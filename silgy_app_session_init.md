### `bool silgy_app_session_init(int ci)`

### Description

Called when new anonymous user session starts.

Learn about [sessions in Silgy](https://github.com/silgy/silgy/wiki/Sessions-in-Silgy).

### Returns

*true* if everything OK. Returning *false* will cause the session to be closed and [silgy_app_session_done()](https://github.com/silgy/silgy/wiki/silgy_app_session_done) will be called. Response status will be set to 500.

### Example
```source.c++
```
