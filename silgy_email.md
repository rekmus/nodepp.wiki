### `bool silgy_email(const char *to, const char *subject, const char *message)`

### Description

Sends an email using sendmail via pipe.

Sender is composed in the following way:

```source.c++
sprintf(sender, "%s <%s@%s>", APP_WEBSITE, EMAIL_FROM_USER, APP_DOMAIN);
```

Default `EMAIL_FROM_USER` is `noreply` and can be redefined by [APP_EMAIL_FROM_USER](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants).

### Returns

TRUE on success, otherwise FALSE.

### Example
```source.c++
silgy_email("john@example.com", "Test message", "This is a test message.");
```
