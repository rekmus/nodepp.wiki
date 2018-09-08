`bool silgy_read_param_int(const char *param, int *dest)`

### Description

Reads integer parameter from `silgy.conf`.

### Return values

Returns *true* if parameter has been found in a config file, otherwise *false*.

### Example
```source.c++
static int M_someSetting=SOME_SETTING_DEFAULT_VALUE;

    // in app_init()
    silgy_read_param("someSetting", &M_someSetting);
```
