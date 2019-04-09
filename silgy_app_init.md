### `bool silgy_app_init(int argc, char *argv[])`

### Description

Called when application starts. Good place to call [init functions](https://github.com/silgy/silgy/wiki/Silgy-functions-and-macros#initializing).

### Returns

*true* if everything is OK. *false* will stop booting process, [silgy_app_done()](https://github.com/silgy/silgy/wiki/silgy_app_done) will be called and application will be terminated.

### Example
```source.c++
bool silgy_app_init(int argc, char *argv[])
{
    /* generated statics */

    prepare_css();

    /* authorization levels */

    silgy_set_auth_level("show",      AUTH_LEVEL_NONE);
    silgy_set_auth_level("dashboard", AUTH_LEVEL_LOGGEDIN);
    /* admin */
    silgy_set_auth_level("logs",      AUTH_LEVEL_ADMIN);

    /* messages */

    silgy_add_message(ERR_PAGE_MAX_SIZE, "EN-US", "You can't add any more elements to this page");

    return true;
}

```
