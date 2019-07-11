## Overview

Silgy provides a multi-language support for application's error messages and strings.

Whenever possible, [MSG()](https://github.com/silgy/silgy/wiki/MSG) and [STR()](https://github.com/silgy/silgy/wiki/STR) macros try to retrieve message/string version that matches user session language. In case when no session is required, preferred user agent'a language of the current request is used.

Language and country codes' comparisons are always case-insensitive.

The first attempt tries to match the language with country code (i.e. "fr-ch"). If exact match can't be found, the next attempt uses only the language code (i.e. "fr"). If still not found, MSG() will return "en-us" message version; STR() will return the string it had been given.

## Error messages

Silgy engine initializes messages for all [error codes](https://github.com/silgy/silgy/wiki/Silgy-error-codes) in "en-us". To add error description in a new language, in [silgy_app_init()](https://github.com/silgy/silgy/wiki/silgy_app_init) or silgy_svc_init() use [silgy_add_message()](https://github.com/silgy/silgy/wiki/silgy_add_message):

```source.c++
silgy_add_message(ERR_NOT_FOUND, "PL-PL", "Nie znaleziono");
```

To retrieve the message use [MSG()](https://github.com/silgy/silgy/wiki/MSG):

```source.c++
OUT("<p>Error: %s</p>", MSG(ERR_NOT_FOUND));
```

## Strings

[STR()](https://github.com/silgy/silgy/wiki/STR) macro provides a convenient way to render pages in client's preferred language with minimal overhead. It also allowes to gradually enhance the list of supported languages without recompiling the code.

To add strings in a new language, *strings.NN-NN* file needs to be present in `$SILGYDIR/bin`.

The file needs to contain the pairs, each pair in a separate line, divided by separator. Default separator is `|` (*pipe*) and can be change with STRINGS_SEP macro.

Here is the sample `strings.pl-pl` file:

```
User|Użytkownik
Password|Hasło
Welcome to Silgy Website|Witaj na stronie Silgy
```

There's no character conversion so the file needs to be in the same code page that the rendered page, typically UTF-8.
