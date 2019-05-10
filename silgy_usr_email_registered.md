### `int silgy_usr_email_registered(int ci)`

### Description

Checks whether email is already registered in `users` table. *ci* is the *connection index* passed by the engine to [silgy_app_main()](https://github.com/silgy/silgy/wiki/silgy_app_main).

silgy_usr_xxx functions directly read the query string / payload data.

Request must contain the following parameters:

* email

### Returns

Returns OK if the email address has not yet been registered, or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_EMAIL_TAKEN
* ERR_INT_SERVER_ERROR

### Example

See `app_process_req` function in [silgy_app.cpp](https://github.com/silgy/tfb/blob/master/src/silgy_app.cpp) in [Toy Facebook](https://github.com/silgy/tfb) project.

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
