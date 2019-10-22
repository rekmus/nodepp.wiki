### `bool silgy_email_attach(const char *to, const char *subject, const char *message, const char *att_name, const char *att_data, int att_data_len)`

### Description

Sends an email using sendmail via pipe. *att_name*, *att_data* and *att_data_len* need to specify the attachement.

Sender is composed in the following way:

```source.c++
sprintf(sender, "%s <%s@%s>", APP_WEBSITE, EMAIL_FROM_USER, APP_DOMAIN);
```

Default `EMAIL_FROM_USER` is `noreply` and can be redefined by [APP_EMAIL_FROM_USER](https://github.com/silgy/silgy/wiki/Silgy-switches-and-constants).

### Returns

TRUE on success, otherwise FALSE.

### Example
```source.c++
char msg[1024];
char *p=msg;

OUTP("Dear %s,\n\n", silgy_usr_name(NULL, NULL, NULL, UID));
OUTP("Thank you for your custom. Please find attached invoice.\n\n");
OUTP("King Regards,\n");
OUTP(APP_WEBSITE);
*p = EOS;

silgy_email_attach(AUS.cust_email, "Invoice", msg, "invoice.pdf", AUS.invoice_data, AUS.invoice_len);
```
