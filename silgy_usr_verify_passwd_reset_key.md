### `int silgy_usr_verify_passwd_reset_key(int ci, char *linkkey, long *uid)`

### Description

Verifies password reset key *linkkey*. *ci* is the *connection index* passed by the engine to [silgy_app_main()](https://github.com/silgy/silgy/wiki/silgy_app_main). *linkkey* is validated against `users_p_resets` table. Also, it has to be not older than 24 hours.

### Returns

Returns OK or one of the error codes:

* ERR_LINK_BROKEN
* ERR_LINK_MAY_BE_EXPIRED
* ERR_INT_SERVER_ERROR

Additionally, upon successful return, it sets *uid* to user id.

### Example

See `app_process_req` function in [silgy_app.cpp](https://github.com/silgy/tfb/blob/master/src/silgy_app.cpp) in [Toy Facebook](https://github.com/silgy/tfb) project.

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
