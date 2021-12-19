### `bool npp_email(const char *to, const char *subject, const char *message)`

### Description

Sends an email using sendmail via pipe.

Sender is composed in the following way:

```source.c++
sprintf(sender, "%s <%s@%s>", NPP_APP_NAME, NPP_EMAIL_FROM_USER, NPP_APP_DOMAIN);
```

Default `NPP_EMAIL_FROM_USER` is `noreply` and can be redefined by [NPP_EMAIL_FROM_USER](https://github.com/rekmus/nodepp/wiki/Node++-switches-and-constants).

### Returns

TRUE on success, otherwise FALSE.

### Example
```source.c++
npp_email("john@example.com", "Test message", "This is a test message.");
```
