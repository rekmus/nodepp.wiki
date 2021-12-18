### `int npp_usr_reset_password(int ci)`

### Description

Resets user password using emailed key. *ci* is the *connection index* passed by the engine to [npp_app_main()](https://github.com/rekmus/nodepp/wiki/npp_app_main).

npp_usr_xxx functions directly read the query string / payload data.

Request must contain the following parameters:

* email (email)
* k (key)
* passwd (new password)
* rpasswd (new password again)

### Returns

Returns OK or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_EMAIL_FORMAT
* ERR_PASSWORD_TOO_SHORT
* ERR_PASSWORD_DIFFERENT
* ERR_LINK_EXPIRED
* ERR_INT_SERVER_ERROR

### Example

See `npp_app_main` function in [npp_app.cpp](https://github.com/silgy/tfb/blob/master/src/npp_app.cpp) in [Toy Facebook](https://github.com/silgy/tfb) project.

### Notes

Requires [USERS](https://github.com/rekmus/nodepp/wiki/Node++-compilation-switches#users) compilation switch.
