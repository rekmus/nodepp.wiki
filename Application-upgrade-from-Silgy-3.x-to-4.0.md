## 5 steps to Silgy 4.0

Silgy 4.0 API is more clear and consistent than the previous one. But it also means that it's not backward compatible. Differences are slight but nevertheless the applications need to be converted.

This is the short guide to help you with converting existing Silgy application to version 4.0.

Silgy started in 2015 as a backbone for my web application and has since evolved to a more serious framework. I've written about a dozen other applications with Silgy and I believe it's now mature enough and that it was right thing to do, that is ‒ to rethink its API to be more clear, consistent and easy googleable.

If you had any trouble with this process, I'll gladly help at silgy.help@gmail.com.

Most applications will probably require only first two steps.

## silgy_app.cpp

1. Engine callbacks names & signatures

The easiest way to complete this might be by opening new [silgy_app.cpp](https://github.com/silgy/silgy/blob/v4.0/src/silgy_app.cpp) and copying and pasting new functions' names with their signatures.

* `app_process_req` → `silgy_app_main`
* `app_async_done` → `silgy_app_continue`
* `app_init` → `silgy_app_init`
* `app_uses_init` → `silgy_app_session_init`
* `app_luses_init` → `silgy_app_user_login`
* `app_uses_reset` → `silgy_app_session_done`
* `app_done` → `silgy_app_done`

2. In `silgy_app_main` replace return values with corresponding [RES_STATUS()](https://github.com/silgy/silgy/wiki/RES_STATUS), i.e.:

```source.c++
return ERR_NOT_FOUND;  // old code
RES_STATUS(404);  // new code
```

3. `app_uses_reset` was using user session index (`usi`). Now `silgy_app_session_done` uses connection index (`ci`), so you can use `US` and `AUS` macros like in any other function. Additionally, you don't need to reset any data in engine session (`US`) as this will be zero-ed by the engine.

4. If you were using `app_gen_page_msg` to render your own custom error page, it's now

```source.c++
void silgy_app_error_page(int ci, int code);
```
and requires APP_ERROR_PAGE to be defined.

5. If you were using `app_get_msg_str` to generate your custom error messages, you now need to add them in [silgy_app_init()](https://github.com/silgy/silgy/wiki/silgy_app_init) using [silgy_add_message()](https://github.com/silgy/silgy/wiki/silgy_add_message).

## silgy_services.cpp
