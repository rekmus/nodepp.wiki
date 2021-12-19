### `int npp_usr_verify_passwd_reset_key(int ci, char *linkkey, int *user_id)`

### Description

Verifies password reset key *linkkey*. *ci* is the *connection index* passed by the engine to [npp_app_main()](https://github.com/rekmus/nodepp/wiki/npp_app_main). *linkkey* is validated against `users_p_resets` table. Also, it has to be not older than 24 hours.

### Returns

Returns OK or one of the error codes:

* ERR_LINK_BROKEN
* ERR_LINK_MAY_BE_EXPIRED
* ERR_INT_SERVER_ERROR

Additionally, upon successful return, it sets *user_id* to user id.

### Example


### Notes

Requires [NPP_USERS](https://github.com/rekmus/nodepp/wiki/Node++-compilation-switches#users) compilation switch.
