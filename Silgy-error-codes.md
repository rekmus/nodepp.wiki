## Engine

Macro|Value|Description
-----|-----|-----
ERR_INVALID_REQUEST|-1|If returned from app_process_req(), it will set response HTTP status to 400
ERR_UNAUTHORIZED|-2|If returned from app_process_req(), it will set response HTTP status to 401
ERR_FORBIDDEN|-3|If returned from app_process_req(), it will set response HTTP status to 403
ERR_NOT_FOUND|-4|If returned from app_process_req(), it will set response HTTP status to 404
ERR_INT_SERVER_ERROR|-5|If returned from app_process_req(), it will set response HTTP status to 500
ERR_SERVER_TOOBUSY|-6|If returned from app_process_req(), it will set response HTTP status to 503
ERR_FILE_TOO_BIG|-7|
ERR_REDIRECTION|-8|
ERR_ASYNC_NO_SUCH_SERVICE|-9|
ERR_ASYNC_TIMEOUT|-10|
ERR_REMOTE_CALL|-11|

## USERS module

### Login

Macro|Value|Description
-----|-----|-----
ERR_INVALID_LOGIN|10|User does not exist or invalid password
ERR_USERNAME_TOO_SHORT|11|User name shorter than MIN_USERNAME_LEN (overwriteable by APP_MIN_USERNAME_LEN)
ERR_USERNAME_CHARS|12|Invalid characters found in user name
ERR_USERNAME_TAKEN|13|User name has already been taken

### Email

Macro|Value|Description
-----|-----|-----
ERR_EMAIL_EMPTY|20|Email is empty but USERSBYEMAIL is set
ERR_EMAIL_FORMAT|21|Invalid email format
ERR_EMAIL_FORMAT_OR_EMPTY|22|Invalid email format, however empty is allowed
ERR_EMAIL_TAKEN|23|Email has already been taken

### Password

Macro|Value|Description
-----|-----|-----
ERR_INVALID_PASSWORD|30|Invalid password
ERR_PASSWORD_TOO_SHORT|31|Password is shorter than MIN_PASSWORD_LEN (overwriteable by APP_MIN_PASSWORD_LEN)

### Repeat password

Macro|Value|Description
-----|-----|-----
ERR_PASSWORD_DIFFERENT|40|Repeated password differs from the original

### Old password

Macro|Value|Description
-----|-----|-----
ERR_OLD_PASSWORD|50|Invalid old password

### Session / other

Macro|Value|Description
-----|-----|-----
ERR_SESSION_EXPIRED|60|
ERR_LINK_BROKEN|61|
ERR_LINK_MAY_BE_EXPIRED|62|
ERR_LINK_EXPIRED|63|
ERR_LINK_TOO_MANY_TRIES|64|
ERR_ROBOT|65|
ERR_WEBSITE_FIRST_LETTER|66|

### Warnings

Macro|Value|Description
-----|-----|-----
WAR_NO_EMAIL|101|
WAR_BEFORE_DELETE|102|
WAR_ULA|103|

### Messages

Macro|Value|Description
-----|-----|-----
MSG_WELCOME|202|
MSG_USER_LOGGED_OUT|203|
MSG_CHANGES_SAVED|204|
MSG_REQUEST_SENT|205|
MSG_PASSWORD_CHANGED|206|
MSG_MESSAGE_SENT|207|
MSG_ACCOUNT_DELETED|208|
