`bool silgy_read_param(const char *param, char *dest)`

### Description

Reads parameter from `silgy.conf`.

### Return values

Returns *true* if parameter has been found in a config file, otherwise *false*.

### Example
```source.c++
static char M_someSetting[256]=SOME_SETTING_DEFAULT_VALUE;

    // in app_init()
    silgy_read_param("someSetting", M_someSetting);
```
