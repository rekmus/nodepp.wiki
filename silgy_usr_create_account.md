### `int silgy_usr_create_account(int ci)`

### Description

Creates user account. *ci* is the *connection index* passed by the engine to `app_process_req`.

### Returns

Returns OK or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_WEBSITE_FIRST_LETTER
* ERR_USERNAME_TOO_SHORT
* ERR_USER_NAME_CHARS
* ERR_USERNAME_TAKEN
* ERR_EMAIL_FORMAT_OR_EMPTY
* ERR_PASSWORD_TOO_SHORT
* ERR_PASSWORD_DIFFERENT
* ERR_INT_SERVER_ERROR

### Example

See `app_process_req` function in [silgy_app.cpp](https://github.com/silgy/tfb/blob/master/src/silgy_app.cpp) in [Toy Facebook](https://github.com/silgy/tfb) project.

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.