### `char *AMT(double value)`

### Description

Converts *value* to formatted string with two decimal digits, considering current session's or request's language and country.

### Returns

Pointer to the string.

### Example
```source.c++
double total = items * price + delivery;
OUT("<p>Total: %s</p>", AMT(total));
```
