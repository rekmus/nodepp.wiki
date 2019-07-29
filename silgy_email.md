### `bool silgy_email(const char *email, const char *subject, const char *message)`

### Description

Sends an email using sendmail via pipe.

### Returns

TRUE on success, otherwise FALSE.

### Example
```source.c++
silgy_email("john@example.com", "Test message", "This is a test message.");
```
