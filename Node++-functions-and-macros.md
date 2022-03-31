## Framework ‒ engine callbacks

Name|Description
----|----
[npp_app_init](https://github.com/rekmus/nodepp/wiki/npp_app_init)|Called when application starts
[npp_app_main](https://github.com/rekmus/nodepp/wiki/npp_app_main)|Called after parsing HTTP request header<br>**Main entry point for a request**
[npp_app_session_init](https://github.com/rekmus/nodepp/wiki/npp_app_session_init)|Called when new anonymous user session starts
[npp_app_user_login](https://github.com/rekmus/nodepp/wiki/npp_app_user_login)|Called after successful authentication
[npp_app_user_logout](https://github.com/rekmus/nodepp/wiki/npp_app_user_logout)|Called when downgrading logged in user session to anonymous
[npp_app_session_done](https://github.com/rekmus/nodepp/wiki/npp_app_session_done)|Called when closing anonymous user session
[npp_app_done](https://github.com/rekmus/nodepp/wiki/npp_app_done)|Called when application shuts down


## Initializing

Name|Description
----|----
[npp_add_message](https://github.com/rekmus/nodepp/wiki/npp_add_message)|Adds error message
[npp_add_to_static_res](https://github.com/rekmus/nodepp/wiki/npp_add_to_static_res)|Adds string to static resources
[npp_read_param_int](https://github.com/rekmus/nodepp/wiki/npp_read_param_int)|Reads integer parameter from npp.conf
[npp_read_param_str](https://github.com/rekmus/nodepp/wiki/npp_read_param_str)|Reads string parameter from npp.conf
[npp_require_auth](https://github.com/rekmus/nodepp/wiki/npp_require_auth)|Sets required authorization level for a resource
[npp_add_host](https://github.com/rekmus/nodepp/wiki/npp_add_host)|Assigns separate resource directories to a host


## Request

Name|Description
----|----
[HOST](https://github.com/rekmus/nodepp/wiki/HOST)|Compares request Host with string
[QS](https://github.com/rekmus/nodepp/wiki/QS)|Retrieves string value from query string
[QSD](https://github.com/rekmus/nodepp/wiki/QSD)|Retrieves double value from query string
[QSF](https://github.com/rekmus/nodepp/wiki/QSF)|Retrieves float value from query string
[QSI](https://github.com/rekmus/nodepp/wiki/QSI)|Retrieves integer value from query string
[QSL](https://github.com/rekmus/nodepp/wiki/QSL)|Retrieves long integer value from query string
[QSU](https://github.com/rekmus/nodepp/wiki/QSU)|Retrieves unsigned integer value from query string
[REQ](https://github.com/rekmus/nodepp/wiki/REQ)|Compares the first part of request URI with string
[REQ_BOT](https://github.com/rekmus/nodepp/wiki/REQ_BOT)|Answers whether request is from a bot
[REQ_COOKIE](https://github.com/rekmus/nodepp/wiki/REQ_COOKIE)|Retrieves a cookie
[REQ_DATA](https://github.com/rekmus/nodepp/wiki/REQ_DATA)|Request payload pointer
[REQ_DELETE](https://github.com/rekmus/nodepp/wiki/REQ_DELETE)|Answers whether request method is DELETE
[REQ_DSK](https://github.com/rekmus/nodepp/wiki/REQ_DSK)|Answers whether request is from desktop user agent
[REQ_GET](https://github.com/rekmus/nodepp/wiki/REQ_GET)|Answers whether request method is GET
[REQ_ID](https://github.com/rekmus/nodepp/wiki/REQ_ID)|Last part of URI
[REQ_LANG](https://github.com/rekmus/nodepp/wiki/REQ_LANG)|User agent primary language
[REQ_METHOD](https://github.com/rekmus/nodepp/wiki/REQ_METHOD)|Request method
[REQ_MOB](https://github.com/rekmus/nodepp/wiki/REQ_MOB)|Answers whether request is from mobile user agent
[REQ_POST](https://github.com/rekmus/nodepp/wiki/REQ_POST)|Answers whether request method is POST
[REQ_PUT](https://github.com/rekmus/nodepp/wiki/REQ_PUT)|Answers whether request method is PUT
[REQ_TAB](https://github.com/rekmus/nodepp/wiki/REQ_TAB)|Answers whether request is from tablet user agent
[REQ_URI](https://github.com/rekmus/nodepp/wiki/REQ_URI)|Request URI
[URI](https://github.com/rekmus/nodepp/wiki/URI)|Compares request URI with string


## Response

Name|Description
----|----
[OUT](https://github.com/rekmus/nodepp/wiki/OUT)|Appends string to the output buffer
[OUT_BIN](https://github.com/rekmus/nodepp/wiki/OUT_BIN)|Appends binary data to the output buffer
[OUT_HTML_HEADER](https://github.com/rekmus/nodepp/wiki/OUT_HTML_HEADER)|Appends standard HTML header to the output buffer
[OUT_HTML_FOOTER](https://github.com/rekmus/nodepp/wiki/OUT_HTML_-FOOTER)|Appends standard HTML footer to the output buffer
[OUT_MSG_DESCRIPTION](https://github.com/rekmus/nodepp/wiki/OUT_MSG_DESCRIPTION)|Writes error message to the output buffer
[OUT_SNIPPET](https://github.com/rekmus/nodepp/wiki/OUT_SNIPPET)|Appends snippet to the output buffer
[OUT_SNIPPET_MD](https://github.com/rekmus/nodepp/wiki/OUT_SNIPPET_MD)|Parses snippet as Markdown and appends result to the output buffer
[REDIRECT_TO_LANDING](https://github.com/rekmus/nodepp/wiki/REDIRECT_TO_LANDING)|Redirects browser to landing page
[RES_COOKIE](https://github.com/rekmus/nodepp/wiki/RES_COOKIE)|Sets a cookie
[RES_CONTENT_DISPOSITION](https://github.com/rekmus/nodepp/wiki/RES_CONTENT_DISPOSITION)|Adds Content-Disposition to response header
[RES_CONTENT_TYPE](https://github.com/rekmus/nodepp/wiki/RES_CONTENT_TYPE)|Sets response content type
[RES_DONT_CACHE](https://github.com/rekmus/nodepp/wiki/RES_DONT_CACHE)|Prevents response from being cached by browser
[RES_KEEP_CONTENT](https://github.com/rekmus/nodepp/wiki/RES_KEEP_CONTENT)|Prevents response content from being reset on error
[RES_LOCATION](https://github.com/rekmus/nodepp/wiki/RES_LOCATION)|Sets response location and changes its status to 303
[RES_STATUS](https://github.com/rekmus/nodepp/wiki/RES_STATUS)|Sets response status


## Session

Name|Description
----|----
[LOGGED](https://github.com/rekmus/nodepp/wiki/LOGGED)|Tells whether current session is logged in or not
[SESSION](https://github.com/rekmus/nodepp/wiki/SESSION)|Engine session structure
[SESSION_DATA](https://github.com/rekmus/nodepp/wiki/SESSION_DATA)|Application session data structure


## Logging

Name|Description
----|----
[ALWAYS](https://github.com/rekmus/nodepp/wiki/ALWAYS)|Write string to log if logLevel > 0
[ERR](https://github.com/rekmus/nodepp/wiki/ERR)|Write string to log as ERROR if logLevel > 0
[WAR](https://github.com/rekmus/nodepp/wiki/WAR)|Write string to log as WARNING if logLevel > 1
[INF](https://github.com/rekmus/nodepp/wiki/INF)|Write string to log if logLevel > 2
[DBG](https://github.com/rekmus/nodepp/wiki/DBG)|Write string to log if logLevel > 3
[DDBG](https://github.com/rekmus/nodepp/wiki/DBG)|Write string to log if NPP_DEBUG is defined


## Asynchronous services

Name|Description
----|----
[CALL_ASYNC](https://github.com/rekmus/nodepp/wiki/CALL_ASYNC)|Calls asynchronous service
[CALL_ASYNC_NR](https://github.com/rekmus/nodepp/wiki/CALL_ASYNC_NR)|Calls asynchronous service without response
[CALL_ASYNC_TM](https://github.com/rekmus/nodepp/wiki/CALL_ASYNC_TM)|Calls asynchronous service with specific timeout
[SVC](https://github.com/rekmus/nodepp/wiki/SVC)|Compares service name with string


## Users

Name|Description
----|----
[npp_usr_activate](https://github.com/rekmus/nodepp/wiki/npp_usr_activate)|Activates user account
[npp_usr_add_user](https://github.com/rekmus/nodepp/wiki/npp_usr_add_user)|Adds new user account without using current session
[npp_usr_change_password](https://github.com/rekmus/nodepp/wiki/npp_usr_change_password)|Changes user password
[npp_usr_create_account](https://github.com/rekmus/nodepp/wiki/npp_usr_create_account)|Creates user account
[npp_usr_email_registered](https://github.com/rekmus/nodepp/wiki/npp_usr_email_registered)|Checks whether email is already registered
[npp_usr_get_avatar](https://github.com/rekmus/nodepp/wiki/npp_usr_get_avatar)|Retrieves user avatar into output buffer
[npp_usr_login](https://github.com/rekmus/nodepp/wiki/npp_usr_login)|Logs user in
[npp_usr_logout](https://github.com/rekmus/nodepp/wiki/npp_usr_logout)|Logs user out
[npp_usr_reset_password](https://github.com/rekmus/nodepp/wiki/npp_usr_reset_password)|Resets user password using the emailed key
[npp_usr_save_account](https://github.com/rekmus/nodepp/wiki/npp_usr_save_account)|Updates user details
[npp_usr_save_avatar](https://github.com/rekmus/nodepp/wiki/npp_usr_save_avatar)|Saves user avatar
[npp_usr_send_message](https://github.com/rekmus/nodepp/wiki/npp_usr_send_message)|Saves message from user
[npp_usr_send_passwd_reset_email](https://github.com/rekmus/nodepp/wiki/npp_usr_send_passwd_reset_email)|Sends password reset link
[npp_usr_verify_passwd_reset_key](https://github.com/rekmus/nodepp/wiki/npp_usr_verify_passwd_reset_key)|Verifies password reset key
[GET_USER_INT](https://github.com/rekmus/nodepp/wiki/GET_USER_INT)|Gets user setting (integer)
[GET_USER_STR](https://github.com/rekmus/nodepp/wiki/GET_USER_STR)|Gets user setting (string)
[SET_USER_INT](https://github.com/rekmus/nodepp/wiki/SET_USER_INT)|Sets user setting (integer)
[SET_USER_STR](https://github.com/rekmus/nodepp/wiki/SET_USER_STR)|Sets user setting (string)


## HTTP and RESTful calls

Name|Description
----|----
[CALL_HTTP](https://github.com/rekmus/nodepp/wiki/CALL_HTTP)|Makes HTTP call with plain char buffers
[CALL_REST](https://github.com/rekmus/nodepp/wiki/CALL_REST)|Makes HTTP call with JSON buffers
[CALL_HTTP_CONTENT_TYPE](https://github.com/rekmus/nodepp/wiki/CALL_HTTP_CONTENT_TYPE)|Returns last CALL_HTTP response status
[CALL_HTTP_STATUS](https://github.com/rekmus/nodepp/wiki/CALL_HTTP_STATUS)|Returns last CALL_HTTP response Content-Type
[CALL_HTTP_HEADER_SET](https://github.com/rekmus/nodepp/wiki/CALL_HTTP_HEADER_SET)|Adds or overwrites CALL_HTTP header
[CALL_HTTP_HEADER_UNSET](https://github.com/rekmus/nodepp/wiki/CALL_HTTP_HEADER_UNSET)|Removes CALL_HTTP header
[CALL_HTTP_HEADERS_RESET](https://github.com/rekmus/nodepp/wiki/CALL_HTTP_HEADERS_RESET)|Removes all previously set CALL_HTTP headers
[CALL_HTTP_DISCONNECT](https://github.com/rekmus/nodepp/wiki/CALL_HTTP_DISCONNECT)|Closes connection open with CALL_HTTP


## JSON

Name|Description
----|----
[JSON_ADD_STR](https://github.com/rekmus/nodepp/wiki/JSON_ADD_STR)|Adds string to JSON object
[JSON_ADD_STR_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_STR_A)|Adds string to JSON array
[JSON_ADD_INT](https://github.com/rekmus/nodepp/wiki/JSON_ADD_INT)|Adds integer to JSON object
[JSON_ADD_INT_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_INT_A)|Adds integer to JSON array
[JSON_ADD_UINT](https://github.com/rekmus/nodepp/wiki/JSON_ADD_UINT)|Adds unsigned integer to JSON object
[JSON_ADD_UINT_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_UINT_A)|Adds unsigned integer to JSON array
[JSON_ADD_LONG](https://github.com/rekmus/nodepp/wiki/JSON_ADD_LONG)|Adds long integer to JSON object
[JSON_ADD_LONG_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_LONG_A)|Adds long integer to JSON array
[JSON_ADD_FLOAT](https://github.com/rekmus/nodepp/wiki/JSON_ADD_FLOAT)|Adds float to JSON object
[JSON_ADD_FLOAT_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_FLOAT_A)|Adds float to JSON array
[JSON_ADD_DOUBLE](https://github.com/rekmus/nodepp/wiki/JSON_ADD_DOUBLE)|Adds double to JSON object
[JSON_ADD_DOUBLE_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_DOUBLE_A)|Adds double to JSON array
[JSON_ADD_BOOL](https://github.com/rekmus/nodepp/wiki/JSON_ADD_BOOL)|Adds bool to JSON object
[JSON_ADD_BOOL_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_BOOL_A)|Adds bool to JSON array
[JSON_ADD_RECORD](https://github.com/rekmus/nodepp/wiki/JSON_ADD_RECORD)|Adds JSON record to JSON object
[JSON_ADD_RECORD_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_RECORD_A)|Adds JSON record to JSON array
[JSON_ADD_ARRAY](https://github.com/rekmus/nodepp/wiki/JSON_ADD_ARRAY)|Adds JSON array to JSON object
[JSON_ADD_ARRAY_A](https://github.com/rekmus/nodepp/wiki/JSON_ADD_ARRAY_A)|Adds JSON array to JSON array
[JSON_COUNT](https://github.com/rekmus/nodepp/wiki/JSON_COUNT)|Returns number of elements in JSON object
[JSON_FROM_STRING](https://github.com/rekmus/nodepp/wiki/JSON_FROM_STRING)|Converts string to JSON object
[JSON_GET_STR](https://github.com/rekmus/nodepp/wiki/JSON_GET_STR)|Gets string from JSON object
[JSON_GET_STR_A](https://github.com/rekmus/nodepp/wiki/JSON_GET_STR_A)|Gets string from JSON array
[JSON_GET_INT](https://github.com/rekmus/nodepp/wiki/JSON_GET_INT)|Gets integer from JSON object
[JSON_GET_INT_A](https://github.com/rekmus/nodepp/wiki/JSON_GET_INT_A)|Gets integer from JSON array
[JSON_GET_UINT](https://github.com/rekmus/nodepp/wiki/JSON_GET_UINT)|Gets unsigned integer from JSON object
[JSON_GET_UINT_A](https://github.com/rekmus/nodepp/wiki/JSON_GET_UINT_A)|Gets unsigned integer from JSON array
[JSON_GET_LONG](https://github.com/rekmus/nodepp/wiki/JSON_GET_LONG)|Gets long integer from JSON object
[JSON_GET_LONG_A](https://github.com/rekmus/nodepp/wiki/JSON_GET_LONG_A)|Gets long integer from JSON array
[JSON_GET_FLOAT](https://github.com/rekmus/nodepp/wiki/JSON_GET_FLOAT)|Gets float from JSON object
[JSON_GET_FLOAT_A](https://github.com/rekmus/nodepp/wiki/JSON_GET_FLOAT_A)|Gets float from JSON array
[JSON_GET_DOUBLE](https://github.com/rekmus/nodepp/wiki/JSON_GET_DOUBLE)|Gets double from JSON object
[JSON_GET_DOUBLE_A](https://github.com/rekmus/nodepp/wiki/JSON_GET_DOUBLE_A)|Gets double from JSON array
[JSON_GET_BOOL](https://github.com/rekmus/nodepp/wiki/JSON_GET_BOOL)|Gets bool from JSON object
[JSON_GET_BOOL_A](https://github.com/rekmus/nodepp/wiki/JSON_GET_BOOL_A)|Gets bool from JSON array
[JSON_GET_RECORD](https://github.com/rekmus/nodepp/wiki/JSON_GET_RECORD)|Gets JSON record from JSON object
[JSON_GET_RECORD_A](https://github.com/rekmus/nodepp/wiki/JSON_GET_RECORD_A)|Gets JSON record from JSON array
[JSON_GET_ARRAY](https://github.com/rekmus/nodepp/wiki/JSON_GET_ARRAY)|Gets JSON array from JSON object
[JSON_GET_ARRAY_A](https://github.com/rekmus/nodepp/wiki/JSON_GET_ARRAY_A)|Gets JSON array from JSON array
[JSON_LOG_DBG](https://github.com/rekmus/nodepp/wiki/JSON_LOG_DBG)|Logs JSON object content on DBG level
[JSON_LOG_INF](https://github.com/rekmus/nodepp/wiki/JSON_LOG_INF)|Logs JSON object content on INF level
[JSON_PRESENT](https://github.com/rekmus/nodepp/wiki/JSON_PRESENT)|Checks field presence in JSON object
[JSON_RESET](https://github.com/rekmus/nodepp/wiki/JSON_RESET)|Removes all elements from JSON object
[JSON_TO_STRING](https://github.com/rekmus/nodepp/wiki/JSON_TO_STRING)|Converts JSON object to string
[JSON_TO_STRING_PRETTY](https://github.com/rekmus/nodepp/wiki/JSON_TO_STRING_PRETTY)|Converts JSON object to pretty string


## Goodies

Name|Description
----|----
[AMT](https://github.com/rekmus/nodepp/wiki/AMT)|Formats amount considering session's or user agent's language
[COPY](https://github.com/rekmus/nodepp/wiki/COPY)|Safely copies NULL-terminated string with UTF-8 awareness
[CSRFT_OK](https://github.com/rekmus/nodepp/wiki/CSRFT_OK)|Verifies CSRF token
[CSRFT_OUT_INPUT](https://github.com/rekmus/nodepp/wiki/CSRFT_OUT_INPUT)|Adds hidden input with CSRF token to the form
[CSRFT_REFRESH](https://github.com/rekmus/nodepp/wiki/CSRFT_REFRESH)|Refreshes CSRF token
[DATE](https://github.com/rekmus/nodepp/wiki/DATE)|Formats date considering session's or user agent's language
[INT](https://github.com/rekmus/nodepp/wiki/INT)|Formats integer considering session's or user agent's language
[MSG](https://github.com/rekmus/nodepp/wiki/MSG)|Returns error message considering session's or user agent's language
[MSG_CAT_GREEN](https://github.com/rekmus/nodepp/wiki/MSG_CAT_GREEN)|Tells whether error code belongs to messages category
[MSG_CAT_ORANGE](https://github.com/rekmus/nodepp/wiki/MSG_CAT_ORANGE)|Tells whether error code belongs to warnings category
[MSG_CAT_RED](https://github.com/rekmus/nodepp/wiki/MSG_CAT_RED)|Tells whether error code belongs to errors category
[npp_admin_info](https://github.com/rekmus/nodepp/wiki/npp_admin_info)|Renders admin info page
[npp_bin2hex](https://github.com/rekmus/nodepp/wiki/npp_bin2hex)|Converts binary data to its hex representation
[npp_convert](https://github.com/rekmus/nodepp/wiki/npp_convert)|Converts string from one CP to another
[npp_email](https://github.com/rekmus/nodepp/wiki/npp_email)|Sends an email
[npp_email_attach](https://github.com/rekmus/nodepp/wiki/npp_email_attach)|Sends email with attachement
[npp_filter_strict](https://github.com/rekmus/nodepp/wiki/npp_filter_strict)|Converts string to be suitable for a file name
[npp_html_esc](https://github.com/rekmus/nodepp/wiki/npp_html_esc)|HTML-escapes string
[npp_html_unesc](https://github.com/rekmus/nodepp/wiki/npp_html_unesc)|HTML-unescapes string
[npp_message](https://github.com/rekmus/nodepp/wiki/npp_message)|Returns an error message
[npp_minify](https://github.com/rekmus/nodepp/wiki/npp_minify)|Minifies CSS or JS
[npp_random](https://github.com/rekmus/nodepp/wiki/npp_random)|Generates random string
[npp_sql_esc](https://github.com/rekmus/nodepp/wiki/npp_sql_esc)|SQL-escapes string
[STR](https://github.com/rekmus/nodepp/wiki/STR)|Returns string version depending on session or user agent's language
[STRM](https://github.com/rekmus/nodepp/wiki/STRM)|Provides simple streaming for C-style strings
[npp_url_encode](https://github.com/rekmus/nodepp/wiki/npp_url_encode)|URI-encodes string
