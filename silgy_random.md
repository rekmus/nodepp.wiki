`void silgy_random(char *dest, int len)`

### Description

Generates random, NULL-terminated string of *len* length. The string will consist of lower- and upper-case letters and digits, i.e. `d7Hdp5N4eSon9alWm1yK`.

### Return values

None.

### Example
```source.c++
char key[32];
silgy_random(key, 30);
```
