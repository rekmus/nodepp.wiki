### `int silgy_usr_save_account(int ci)`

### Description

Saves or deletes user account. *ci* is the *connection index* passed by the engine to [silgy_app_main()](https://github.com/silgy/silgy/wiki/silgy_app_main). Existing password (*opasswd*) must be present to make any changes to the user account.

silgy_usr_xxx functions directly read the query string / payload data.

Request must contain the following parameters:

* email
* passwd
* rpasswd
* opasswd

and optionally:

* login
* name
* about
* delete

### Returns

Returns OK or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_EMAIL_EMPTY
* ERR_EMAIL_FORMAT
* ERR_EMAIL_FORMAT_OR_EMPTY
* ERR_EMAIL_TAKEN
* ERR_PASSWORD_TOO_SHORT
* ERR_PASSWORD_DIFFERENT
* ERR_OLD_PASSWORD
* WAR_BEFORE_DELETE
* MSG_ACCOUNT_DELETED
* ERR_INT_SERVER_ERROR

### Example

See `app_process_req` function in [silgy_app.cpp](https://github.com/silgy/tfb/blob/master/src/silgy_app.cpp) in [Toy Facebook](https://github.com/silgy/tfb) project.

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
