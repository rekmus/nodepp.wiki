## Overview

Silgy provides a multi-language support for application's error messages and strings.

## Error messages

Silgy engine initializes messages for all [error codes](https://github.com/silgy/silgy/wiki/Silgy-error-codes) in "EN-US". To add error description in a new language, in [silgy_app_init()](https://github.com/silgy/silgy/wiki/silgy_app_init) or silgy_svc_init() use [silgy_add_message()](https://github.com/silgy/silgy/wiki/silgy_add_message):

```source.c++
silgy_add_message(ERR_NOT_FOUND, "PL-PL", "Nie znaleziono");
```
