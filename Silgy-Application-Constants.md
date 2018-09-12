Silgy engine and library use a number of constants, defined as macros in the header files. You can use [silgy_app.h](https://github.com/silgy/silgy/blob/master/src/silgy_app.h) to redefine some of them, like for example minimum username and password length:

```
#define APP_MIN_USERNAME_LEN  2
#define APP_MIN_PASSWORD_LEN  0
```
If not present in silgy_app.h, they will have their default values defined in silgy.h and silgy_lib.h.

Macro|Description|Default
-----|-----|-----
APP_WEBSITE|Website name, for example used in [OUT_HTML_HEADER](https://github.com/silgy/silgy/wiki/OUT_HTML_HEADER) macro|Silgy Web Application
APP_DOMAIN|Domain name, for example used in redirections with [DOMAINONLY](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#domainonly) compilation switch|
APP_DESCRIPTION|If defined, it will be used by [OUT_HTML_HEADER](https://github.com/silgy/silgy/wiki/OUT_HTML_HEADER) macro, in html header| 
