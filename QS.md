### `bool QS(const char *param, QSVAL variable)`

### Description

Searches query string for *param* and if found, URI-decodes it, and copies its value to *variable*. For POST, PUT and DELETE methods it assumes query string is in payload.

QSVAL is just a typedef for C-style string, long enough to hold the value, as QS makes the check.  

### Returns

Returns *true* if param is present in query string, otherwise *false*.

### Example
```source.c++
QSVAL qs_firstname;

if ( QS("firstname", qs_firstname) )
    OUT("<p>Welcome %s!</p>", qs_firstname);
```
QS comes in four SQL- and XSS-injection security flavours:  
  
QS - default - behaviour depends on [QS_DEF_](https://github.com/silgy/silgy/wiki/Silgy-compilation-switches#qs_def_html_escape-qs_def_sql_escape-qs_def_dont_escape) compilation switch (by default it's QS_DEF_HTML_ESCAPE).  
QS_HTML_ESCAPE - value is HTML-escaped  
QS_SQL_ESCAPE - value is SQL-escaped  
QS_DONT_ESCAPE - value is not escaped  
  
And the fifth one:  
  
QS_RAW - value is not URI-decoded  
