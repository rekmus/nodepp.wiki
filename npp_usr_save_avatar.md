### `int npp_usr_save_avatar(int ci, int user_id)`

### Description

Saves user avatar. *ci* is the *connection index* passed by the engine to [npp_app_main()](https://github.com/rekmus/nodepp/wiki/npp_app_main). *user_id* is the user id.

npp_usr_xxx functions directly read the query string / payload data.

Request must contain the following parameters:

* data

It needs to be an image file uploaded as a multipart payload. File size must not exceed NPP_MAX_AVATAR_SIZE (currently 64 KiB).

### Returns

Returns OK or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_FILE_TOO_BIG
* ERR_INT_SERVER_ERROR

### Example


### Notes

Requires [NPP_USERS](https://github.com/rekmus/nodepp/wiki/Node++-compilation-switches#users) compilation switch.
