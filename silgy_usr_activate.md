### `int silgy_usr_activate(int ci)`

### Description

Activates user account. *ci* is the *connection index* passed by the engine to [silgy_app_main()](https://github.com/silgy/silgy/wiki/silgy_app_main).

silgy_usr_xxx functions directly read the query string / payload data.

Request must contain the following parameters:

* k – activation key present in users_activations table.

### Returns

Returns OK or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_INVALID_LOGIN
* ERR_SERVER_TOOBUSY
* ERR_INT_SERVER_ERROR

### Example

See `app_process_req` function in [silgy_app.cpp](https://github.com/silgy/tfb/blob/master/src/silgy_app.cpp) in [Toy Facebook](https://github.com/silgy/tfb) project.

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
