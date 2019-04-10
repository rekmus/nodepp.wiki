### `usession_t US`

### Description

Simplifies access to the engine session structure linked to current connection.

Available both in silgy_app as well as silgy_svc. In silgy_app process *ci* is required.

### Returns

One of the usession_t member.

### Example
```source.c++
sprintf(sql, "UPDATE documents SET address='%s' WHERE user_id=%ld", AUS.address, US.uid);
```
