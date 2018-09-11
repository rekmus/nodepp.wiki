### `int silgy_usr_send_message(int ci)`

### Description

Saves a message from user. *ci* is the *connection index* passed by the engine to `app_process_req`. The message is saved in `users_messages` table.

Request must contain the following parameters:

* msg_box

and optionally:

* email

### Returns

Returns OK or one of the error codes:

* ERR_INVALID_REQUEST
* ERR_INT_SERVER_ERROR

### Example

See `app_process_req` function in [silgy_app.cpp](https://github.com/silgy/tfb/blob/master/src/silgy_app.cpp) in [Toy Facebook](https://github.com/silgy/tfb) project.

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
