### `int silgy_usr_login(int ci)`

### Description

Logs user in. *ci* is the *connection index* passed by the engine to `app_process_req`.

### Returns

Returns OK or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_INT_SERVER_ERROR
* ERR_INVALID_LOGIN
* ERR_SERVER_TOOBUSY

### Example

See `app_process_req` function in [silgy_app.cpp](https://github.com/silgy/tfb/blob/master/src/silgy_app.cpp) in [Toy Facebook](https://github.com/silgy/tfb) project.

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
