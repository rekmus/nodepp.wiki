### `int silgy_usr_login(int ci)`

### Description

Logs user in. *ci* is the *connection index* passed by the engine to [silgy_app_main()](https://github.com/silgy/silgy/wiki/silgy_app_main).

silgy_usr_xxx functions directly read the query string / payload data.

Request must contain the following parameters:

If no USERSBY... compilation switch is present or [USERSBYLOGIN](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#usersbylogin) is present:

* login
* passwd

If [USERSBYEMAIL](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#usersbyemail) compilation switch is present:

* email
* passwd

and optionally:

* keep

*login* parameter can contain either login or email. Database lookup is case-insensitive.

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
