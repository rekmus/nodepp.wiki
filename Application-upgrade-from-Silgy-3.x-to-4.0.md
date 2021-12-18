## 6 steps to Node++ 4.0

Node++ 4.0 API is more clear and consistent than the previous one. But it also means that it's not backward compatible. Differences are slight but nevertheless the applications need to be converted.

This is the short guide to help you with converting existing Node++ application to version 4.0.

If you had any trouble with this process, don't hesitate to ask: silgy.help@gmail.com.

Most applications will probably require only the first three steps.

## npp_app.cpp

1. Rename engine callbacks & update signatures

    The easiest way to complete this might be by opening new [npp_app.cpp](https://github.com/rekmus/nodepp/blob/master/src/npp_app.cpp) and copying and pasting new functions' names with their signatures.

    * `app_process_req` → `npp_app_main`
    * `app_init` → `npp_app_init`
    * `app_uses_init` → `npp_app_session_init`
    * `app_luses_init` → `npp_app_user_login`
    * `app_uses_reset` → `npp_app_session_done`
    * `app_done` → `npp_app_done`

1. You need to add a definition for [npp_app_user_logout()](https://github.com/rekmus/nodepp/wiki/npp_app_user_logout):

    ```source.c++
    void npp_app_user_logout(int ci)
    {
    }
    ```

1. In `npp_app_main()` replace return values with corresponding [RES_STATUS()](https://github.com/rekmus/nodepp/wiki/RES_STATUS), i.e.:

    ```source.c++
    return ERR_NOT_FOUND;  // old code
    RES_STATUS(404);       // new code
    ```

1. `app_uses_reset()` was using user session index (`usi`). Now `npp_app_session_done()` uses connection index (`ci`), so you can use [US](https://github.com/rekmus/nodepp/wiki/US) and [AUS](https://github.com/rekmus/nodepp/wiki/AUS) macros like in any other function. Additionally, you don't need to reset any data in engine session (`US`) as this will be zero-ed by the engine. You can read more about [sessions in Node++ here](https://github.com/rekmus/nodepp/wiki/Sessions-in-Node++).

1. If you were using `app_gen_page_msg()` to render your own custom error page, you need now to define:

    ```source.c++
    void npp_app_error_page(int ci, int code)
    {
        // your code here
    }
    ```
    You also need to add APP_ERROR_PAGE switch to `npp_app.h`.

1. If you were using `app_get_msg_str()` to provide your error messages, you now need to add them in [npp_app_init()](https://github.com/rekmus/nodepp/wiki/npp_app_init) using [npp_add_message()](https://github.com/rekmus/nodepp/wiki/npp_add_message).


## ASYNC

If you are using ASYNC module, there are couple of additional steps:

### npp_app

1. Rename **app_async_done** to **[npp_app_continue](https://github.com/rekmus/nodepp/wiki/npp_app_continue)**.

1. Replace macro `S` with [SVC](https://github.com/rekmus/nodepp/wiki/SVC).

1. Replace `err_code` with `ASYNC_ERR_CODE`.

### npp_svc

1. Rename **npp_services.cpp** to **npp_svc.cpp**. Remember about [ms](https://github.com/rekmus/nodepp/blob/master/src/ms) script.

1. Rename engine callbacks & update signatures

    * `services_init` → `npp_svc_init`
    * `service_app_process_req` → `npp_svc_main`
    * `services_done` → `npp_svc_done`

1. Replace macro `S` with [SVC](https://github.com/rekmus/nodepp/wiki/SVC).

1. Replace npp_svc_main's returns with setting the ASYNC_ERR_CODE.
