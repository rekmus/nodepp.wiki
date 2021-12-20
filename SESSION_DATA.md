### `app_session_data_t SESSION_DATA`

### Description

Simplifies access to the application session structure assigned to current connection.

Connection index (*ci*) is required.

### Returns

One of the app_session_data_t member.

### Example
```source.c++
sprintf(sql, "UPDATE documents SET address='%s' WHERE user_id=%d", SESSION_DATA.address, SESSION.user_id);
```
