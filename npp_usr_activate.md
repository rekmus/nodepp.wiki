### `int npp_usr_activate()`

### Description

Activates user account.

npp_usr_xxx functions directly read the query string / payload data.

Request must contain the following parameters:

* k – activation key present in users_activations table.

### Returns

Returns OK or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_INVALID_LOGIN
* ERR_SERVER_TOOBUSY
* ERR_INT_SERVER_ERROR

### Example


### Notes

Requires [NPP_USERS](https://github.com/rekmus/nodepp/wiki/USERS-Module) compilation switch.
