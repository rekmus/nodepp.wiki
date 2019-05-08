### `void silgy_admin_info(int ci, int users, admin_info_t ai[], int ai_cnt, bool header_n_footer)`

### Description

Renders admin info page showing uptime, the main counters, memory usage and recently seen users (if USERS module is enabled).

**users** is the number of last seen users to show; if 0, users table will not be shown;  
**ai** is the pointer to a structure describing additional columns to be shown;  
**ai_cnt** is the number of ai records;  
**header_n_footer** if TRUE, then standard HTML [header](https://github.com/silgy/silgy/wiki/OUT_HTML_HEADER) & [footer](https://github.com/silgy/silgy/wiki/OUT_HTML_-FOOTER) will be added;

By default, the following columns will be shown: id, email, name, created, last_login, visits (desktop) or email, last_login, visits (mobile). If no other columns are required, then ai can be NULL and ai_cnt will be ignored.

### Returns

None

### Example
```source.c++
    // ...
    else if ( REQ("dashboard") )
    {
        if ( ADMIN )
        {
            admin_info_t ai[]={
                {"SELECT COUNT(*) FROM sites WHERE user_id=id", "Pages", "long"},
                {"SELECT COUNT(*) FROM site_content WHERE user_id=id", "Entries", "long"}
            };

            silgy_admin_info(ci, 20, ai, 2, true);
        }
        else
            gen_page_dashboard(ci);
    }
```

### Notes
