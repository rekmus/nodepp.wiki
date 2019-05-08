### `void silgy_admin_info(int ci, int rows, admin_info_t ai[], int ai_cnt)`

### Description

Renders admin info page showing uptime, the main counters, memory usage and recently seen users (if USERS module is enabled).

### Returns

None

### Example
```source.c++
    else if ( REQ("dashboard") )
    {
        if ( ADMIN )
        {
            admin_info_t ai[]={
                {"SELECT COUNT(*) FROM sites WHERE user_id=id", "Pages", "long"},
                {"SELECT COUNT(*) FROM site_content WHERE user_id=id", "Entries", "long"}
            };

            silgy_admin_info(ci, 20, ai, 2);
        }
        else
            gen_page_dashboard(ci);
    }
```

### Notes
