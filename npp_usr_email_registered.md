### `int npp_usr_email_registered()`

### Description

Checks whether email is already registered in `users` table.

npp_usr_xxx functions directly read the query string / payload data.

Request must contain the following parameters:

* email

### Returns

Returns OK if the email address has not yet been registered, or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_EMAIL_TAKEN
* ERR_INT_SERVER_ERROR

### Example


### Notes

Requires [NPP_USERS](https://github.com/rekmus/nodepp/wiki/USERS-Module) compilation switch.
