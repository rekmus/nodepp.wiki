### `void silgy_usr_logout(int ci)`

### Description

Logs user out. *ci* is the *connection index* passed by the engine to [silgy_app_main()](https://github.com/silgy/silgy/wiki/silgy_app_main).

### Returns

None

### Example

See `app_process_req` function in [silgy_app.cpp](https://github.com/silgy/tfb/blob/master/src/silgy_app.cpp) in [Toy Facebook](https://github.com/silgy/tfb) project.

### Notes

Requires [USERS](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#users) compilation switch.
